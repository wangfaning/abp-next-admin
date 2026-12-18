# KubeSphere 离线部署与 CI/CD 可行性方案

日期：2026-12-18（Asia/Shanghai）

调查对象：`/workspace`（`abp-next-admin`）。本文只记录结论和落地顺序，不修改业务代码。

## 1. 结论

可以落地。按 KubeSphere 官方现行离线安装来做，不用博客园文章里的 KubeKey 3.1.9 步骤当生产流程。

持续集成放在集群外的构建机上。持续交付第一期用 Kubernetes 清单发布，每个业务进程保持 1 个副本。这样能接到已经收口的目标：一台机器宕机后，管理后台在几分钟内恢复登录和使用。

KubeSphere 4 的 DevOps 扩展（Jenkins，以及之后的 Argo CD）可以后装。它的默认构建代理是 Maven 镜像，编不过本仓库的 .NET 和 pnpm 前端。两台 worker 还要跑数据库和业务进程，不把编译放进集群。

## 2. 目标边界

做到这三件事：

- 坏一台 master，Kubernetes API 仍可用。
- 坏一台 worker，同一个 Pod 在另一台 worker 上重新起来，库和上传的文件还在。
- 中断只发生在故障和发布的那几分钟。

不包含：机柜或交换机整段断电、两个节点同时坏、宕机瞬间用户毫无感觉、短信和 Webhook 恰好只发一次。

业务进程保持 1 个副本。雪花 ID 冲突、Quartz 重复触发、CAP 重复消费、SignalR 粘性，都只在副本数大于 1 时出现。

## 3. 仓库现状

本仓库能在单机 Docker Compose 上做演示，不能把现有文件直接导入 KubeSphere。

| 已有 | 路径 | 和集群的关系 |
| --- | --- | --- |
| 演示 Compose | `/workspace/docker-compose.yml`、`docker-compose.override.yml`、`docker-compose.override.configuration.yml`、`docker-compose.middleware.yml` | 业务服务只有构建上下文，没有镜像名。连接串指向 `host.docker.internal`，环境是 `Development` |
| 演示说明 | `/workspace/deploy/README.md`、`/workspace/deploy/deploy.ps1` | 说明不建议生产。脚本在 Windows 上先起中间件，再 `dotnet publish`，最后 `docker-compose up` |
| 运行时 Dockerfile | 各 HttpApi.Host 下的 `Dockerfile`，以及 `/workspace/gateways/internal/LINGYUN.MicroService.Internal.ApiGateway/src/LINGYUN.MicroService.Internal.Gateway/Dockerfile` | 复制已经 publish 的目录。网关基础镜像是 `aspnet:8.0`，其余多为 `aspnet:9.0`。没有 `USER`，进程以 root 运行 |
| 单体镜像 | `/workspace/aspnet-core/services/LY.AIO.Applications.Single/Dockerfile`、`LY.MicroService.Applications.Single/Dockerfile` | 只有这两份写了 `TZ=Asia/Shanghai` |
| 前端 | `/workspace/apps/vue/Dockerfile`、`apps/vue/docker/nginx/nginx.conf`、`apps/vue/.env.production` | 生产认证地址写进 `_app.config.js`。Compose 里的 `VITE_GLOB_AUTHORITY` 不会改这个文件。Nginx 上传限制 50MB，代理读超时 1 分钟 |
| 网关路由 | `/workspace/gateways/internal/LINGYUN.MicroService.Internal.ApiGateway/src/LINGYUN.MicroService.Internal.Gateway/yarp.json` | 下游是宿主机端口，例如 `http://auth-server:44385`、`http://admin-api:30010`。容器内进程听 80 |
| 唯一的 Kubernetes YAML | `/workspace/aspnet-core/templates/micro/content/deploy/deployment.yaml` | 微服务模板占位，不是本仓库的服务。使用 `hostPath`，`ingressClassName: nginx` |
| 数据库迁移 | `/workspace/aspnet-core/migrations/` | 由 `deploy.ps1` 在 Compose 之前执行。没有对应的 Kubernetes Job |
| 对象存储 | `PlatformManagementHttpApiHostModule.Configure.cs` 中的 `OssManagement:UseMinio` | 可切到 MinIO。本方案第一期用复制卷挂现有文件目录，不启用 MinIO |
| 定时任务 | 各服务 `appsettings.Development.json` 的 `Quartz:UsePersistentStore` | 默认 `false`。其下的 `quartz.jobStore.clustered: true` 不会生效。副本数为 1 时打开持久化即可 |
| 临时文件清理 | `OssObjectTempCleanupBackgroundWorker.cs` | 已使用分布式锁 |

全库没有 KubeSphere、KubeKey、Helm Chart 或 Kustomize。`/workspace/tye.yaml` 是本地进程编排。

认证客户端入库后的根地址在 `IdentityServer` 的开发配置里是 `http://127.0.0.1:3100/`。只改文件不会更新已经写入数据库的客户端。

## 4. 公开方案对照

材料来自 KubeSphere 官方文档、镜像清单站和 DevOps 扩展说明。博客园那篇文章只作对照，不作为安装步骤。

### 4.1 官方离线安装

[离线安装 Kubernetes 和 KubeSphere](https://docs.kubesphere.com.cn/v4.3.0/03-installation-and-upgrade/02-install-kubesphere/02-offline-install-kubernetes-and-kubesphere/)（页面标注更新于 2026-10-29）使用 **KubeKey v4**：

1. 在能上网的机器上，用 [get-images.kubesphere.io](https://get-images.kubesphere.io/) 生成 `config.yaml`。
2. 执行 `package.sh` 打出离线包。
3. 把离线包拷进内网，推到私有镜像仓库。
4. 安装 Kubernetes 和 KubeSphere。

文档中的 Kubernetes 版本列到 v1.32.11、v1.33.7、v1.34.3。社区版需要自己在联网机器上打包。打包依赖 `tar`；配置里若包含 Helm Chart，打包机要先装 Helm。国内拉取设置 `KKZONE=cn`。

官方对生产环境的要求：

- 至少 5 台集群机器：3 台控制面、2 台 worker。多控制面必须事先做高可用。
- Harbor 不能和 Kubernetes 节点放在同一台机器上。安装过程会重启容器运行时，同一台机器上的仓库会中断。
- 默认存储是节点本地盘。生产环境使用外接或可复制的存储。
- 正文列出的系统是 Ubuntu 18.04/20.04/22.04/24.04、Debian 10/11、CentOS 8、AlmaLinux 9.0、麒麟 v10。openEuler 出现在镜像站的软件包选项里，不在这段正文列表里。
- 生产建议每台节点至少 8 核、16GB 内存、200GB 磁盘，容器运行时目录另挂磁盘。文档里的最低值（2 核、4GB）只够把集群装起来。
- 节点时间必须同步。`/etc/resolv.conf` 里的 DNS 必须可用。

v4.1 离线文档里，安装 `ks-core` 时可以用 `--set ha.enabled=true,redisHA.enabled=true` 打开 KubeSphere 自身的高可用。以实际下载的 Chart 参数为准。

### 4.2 博客方案不作为生产步骤

[基于 KubeKey 3.1.9 的文章](https://www.cnblogs.com/kubesphere/p/18904506) 以及英文稿 [kubesphere.io 同题博客](https://kubesphere.io/blogs/quick-deployment-of-high-availability-kubernetes-1.33.0-cluster-based-on-kubekey-3.1.9/) 演示的是 KubeKey 3.1.9、Kubernetes v1.33.0、Harbor v2.10.1、KubeSphere v4.1.3。示例配置里控制面和 etcd 都只有一台，标题中的高可用并没有落在配置上。同一篇文章的清单版本和集群 YAML 版本也不一致（v1.33.0 与 v1.32.2）。

kube-vip 靠二层免费 ARP。跨网段、云上 VPC 或禁止免费 ARP 时，虚拟 IP 不会漂。已有外部负载均衡器时，用负载均衡器地址，不要再叠一层 kube-vip。

### 4.3 CI/CD

[DevOps 扩展说明](https://docs.kubesphere.co/v4.2.0/11-use-extensions/02-devops/01-overview/)：KubeSphere 4 的流水线是扩展组件。Jenkins 控制器以 Pod 运行，配置放在持久卷上；Agent 按任务动态创建。控制器挂掉后可以拉起新 Pod 并挂回原卷，正在跑的编译会中断。扩展还描述了基于 Argo CD 的持续交付。

[把 Harbor 接进流水线](https://docs.kubesphere.com.cn/v4.2.0/11-use-extensions/02-devops/10-how-to-integrate/02-harbor/) 的示例 Agent 标签是 `maven`。离线环境必须在 get-images 勾选 DevOps，否则 `devops-jenkins`、`inbound-agent` 以及 DevOps 依赖的 MinIO 等镜像不会进离线包。社区讨论见 [离线启用 DevOps 的镜像列表](https://ask.kubesphere.com.cn/forum/d/23814-guan-yu-chi-xian-qi-yong-devops-ru-he-huo-qu-quan-bu-xiang-guan-de-jing-xiang-lie-biao)。

[Jenkins 与 Argo 的单集群实践](https://kubesphere.io/zh/blogs/jenkins+argo-for-single-cluster-cd/) 写的是 KubeSphere 3.4 时代的内置 Argo。v4 以扩展组件文档为准，不能把 3.4 的界面步骤直接套过来。

## 5. 推荐方案

```text
联网打包机
  get-images 生成 config.yaml
  KubeKey v4 打离线包
        |
        v
内网 Harbor（独立机器，不加入集群）
        |
        +---- 3 台 master（控制面高可用）
        |
        +---- 2 台 worker（复制卷、业务副本数 1）
        |
        +---- 构建机（.NET SDK、Node、pnpm、Docker）
                 编译、推镜像、执行迁移 Job、更新工作负载
```

第一期不安装 DevOps 扩展，离线包更小，worker 也不跑 Jenkins。构建机上的脚本等价于现在的 `deploy/deploy.ps1`，改为 Linux，产物改为镜像和清单。

第二期再勾选 DevOps 重打离线包。自建包含 .NET SDK 和 pnpm 的 Agent 镜像。Jenkinsfile 只调用同一套构建和推送。清单进内网 Git、手工发布演练通过之后，再开 Argo CD。

存储不用安装器默认的本地盘。使用能在两台 worker 之间复制的卷，镜像事先打进离线包。MySQL 8.0、带密码并打开 AOF 的 Redis、RabbitMQ，以及平台服务的文件目录，都放在这种卷上。

应用配置收成一套：

- 环境 `Production`，时区 `Asia/Shanghai`，`ASPNETCORE_HTTP_PORTS` 与探针、Service 相同。
- 只部署 IdentityServer 这一套认证。签名证书以 Secret 挂载同一份文件。
- 对外一个 HTTPS 域名。页面、`/connect/`、`/api/`、`/signalr-hubs/` 都走它。上传限制 50MB，实时连接超时大于 1 小时。
- 签发地址、`App:SelfUrl`、`_app.config.js` 里的认证地址都写成这个域名，并改一次数据库里的客户端根地址。
- YARP 下游改为 Service 名和容器端口。
- 库名只保留一种写法。迁移和初始化 SQL 做成发布前的 Job。
- Quartz 打开 `UsePersistentStore`，副本数仍为 1。
- 不启用 AgileConfig。Elasticsearch 不放在登录和业务请求的路径上。
- 镜像拉取策略 `IfNotPresent`，两台 worker 事先拉好镜像。Harbor 短时不可用时，故障切换仍能用本地镜像。

## 6. 落地步骤

### 步骤 1：定机器和版本

| 角色 | 数量 | 说明 |
| --- | --- | --- |
| 打包机 | 1 | 能上网，磁盘不少于 150GB |
| Harbor | 1 | 建议 8 核 16GB，不加入集群 |
| master | 3 | 控制面和 etcd |
| worker | 2 | 建议每台 8 核、16GB，容器运行时目录另挂磁盘 |
| 构建机 | 1 | 可与打包机同一台，只要内网能访问 Harbor 和 API |

在 get-images 选定文档列出的一个 Kubernetes 小版本。打包配置和集群配置使用同一个版本。第一期只勾选 KubeSphere 本体、网关和存储组件。系统优先 Ubuntu 22.04 或 AlmaLinux 9。

### 步骤 2：安装离线平台

1. 打包机设置 `KKZONE=cn`，安装 KubeKey v4。
2. 用网站生成的 `config.yaml` 执行 `package.sh`。
3. 离线包拷进内网。Harbor 单独安装，业务项目设为私有。
4. 按官方高可用说明配置 3 台控制面的入口。已有负载均衡器就用它的地址。
5. 创建集群，安装 `ks-core`，镜像仓库地址指向这台 Harbor。
6. 创建复制存储类，确认动态卷能在两台 worker 之间挂载。

### 步骤 3：准备基础镜像

在能上网的构建机上安装 .NET SDK、Node、pnpm 和 Docker。拉取并推到 Harbor 的固定标签：

- 网关使用的 `aspnet:8.0`
- 其余服务使用的 `aspnet:9.0`
- `nginx`
- `mysql:8.0`
- 带密码的 Redis
- RabbitMQ

不要推送无标签的 `mysql`。MySQL 8.4 已删除 `--default-authentication-plugin=mysql_native_password`，现有 Compose 里的启动参数在浮动标签上会失败。

### 步骤 4：第一次用清单发布

清单按第 5 节的配置编写。发布顺序：

1. 复制卷上的 MySQL、Redis、RabbitMQ。
2. 迁移 Job，以及原先只在空数据目录执行的初始化 SQL。
3. 认证服务、各 API、网关、前端。
4. Ingress。

然后停掉一台 worker，确认 Pod 在另一台上变为 Ready，并且能用对外域名登录。

### 步骤 5：收成构建机上的一条流水线

内网 Git 保存清单和脚本。有新版本时构建机执行：

1. `dotnet publish`
2. 构建 Vue，按目标域名写 `_app.config.js`
3. 构建镜像并推到 Harbor
4. 执行迁移 Job
5. 更新工作负载镜像

这一步不依赖集群里的 Jenkins。

### 步骤 6：需要控制台流水线时再装 DevOps

1. 打包机在 get-images 勾选 DevOps，重新打离线包并导入 Harbor。
2. 从扩展组件安装 DevOps。Jenkins 的数据卷使用复制存储。
3. 自建 Agent 镜像，内含 .NET SDK 和 pnpm，推到 Harbor。
4. Jenkinsfile 只调用步骤 5。不要使用文档示例里的 `maven` 容器编译本仓库。
5. 清单已在 Git 中、手工发布演练通过之后，再启用 Argo CD。

### 步骤 7：留下可恢复的证据

- etcd 定期快照
- Harbor 备份
- MySQL 备份
- 对外域名的存活探测
- 一次单台 worker 断电记录，写下从断电到能够登录的时间

## 7. 收口后仍接受的事项

- 发布和故障切换各有一次中断，一般是一两分钟到几分钟。
- 进程被杀死时，RabbitMQ 可能把未确认的消息再投递一次。管理后台里这是一次重复操作。短信、支付和对外 Webhook 的「恰好一次」不在本次目标内。
- 两台 worker 或两台 master 同时损坏、整个网段断电，不在本次目标内。
- 容器以 root 运行、镜像层中曾经打进过口令、OAuth 客户端密钥出现在前端静态文件里，属于安全加固，不阻挡这次上线。

若目标改成「一台机器宕机时请求不中断」，副本数必须大于 1。那时雪花 ID（各服务把 `WorkerId` 写死，且 `IdentityServer` 与 `AuthServer` 都使用 1）、Quartz、CAP 和 SignalR 会重新成为必须改代码才能消除的问题。那不是本方案。

## 8. 参考

- [KubeSphere v4.3 离线安装](https://docs.kubesphere.com.cn/v4.3.0/03-installation-and-upgrade/02-install-kubesphere/02-offline-install-kubernetes-and-kubesphere/)
- [get-images.kubesphere.io](https://get-images.kubesphere.io/)
- [KubeSphere v4.1 离线安装（含 `ha.enabled` 说明）](https://www.kubesphere.io/zh/docs/v4.1/03-installation-and-upgrade/02-install-kubesphere/04-offline-installation/)
- [DevOps 扩展概述](https://docs.kubesphere.co/v4.2.0/11-use-extensions/02-devops/01-overview/)
- [将 Harbor 集成到流水线](https://docs.kubesphere.com.cn/v4.2.0/11-use-extensions/02-devops/10-how-to-integrate/02-harbor/)
- [KubeKey 3.1.9 博客（只作对照）](https://www.cnblogs.com/kubesphere/p/18904506)
