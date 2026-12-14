# GitLab CE 离线部署与日常维护

把 GitLab 的 RPM 包拷到内网，执行本地安装，终端却开始尝试访问外部软件源。原因很简单：本地文件只解决了主包从哪里来的问题，包管理器还要为它寻找依赖。

本文以一台只能访问内网的服务器为例，用 GitLab CE 的 Linux 软件包完成单机部署。验收分三步：断开外部软件源后能安装，另一台开发机能克隆和推送代码，换一台机器还能用备份恢复项目。

## 一、先确定版本和访问入口

早期部署笔记使用了 CentOS 7 和 GitLab 17.1 系列。复盘这类环境时可以沿用 RPM 部署思路，新装时应从 [GitLab 支持的平台列表](https://docs.gitlab.com/install/package/)重新选择系统和版本。以下命令适用于使用 DNF 4 的 EL 系统，假设由 GitLab 自带的 NGINX 直接提供 HTTPS 服务。

准备两台机器。联网机负责下载软件包，离线机负责安装。分别执行以下命令，核对系统版本和 CPU 架构。

```bash
cat /etc/os-release
uname -m
df -h /var /etc
```

联网机应尽量使用与目标机相同的系统镜像和软件源快照。提前为代码仓库、数据库、构建产物及本地备份预留空间。

本文使用虚构入口 `https://gitlab.example.com:8443`。部署前让服务器和开发机都能通过内网 DNS 解析该域名，准备包含该域名的证书，并在客户端信任签发证书的内部 CA。两端还要与内网时间源同步，避免证书校验和日志排查出现偏差。

## 二、制作离线安装包

### 在联网机下载主包和依赖

先按 GitLab 官方安装说明配置 **CE** 软件源，启用与目标系统匹配的基础仓库。安装下载插件后查看可选版本。

```bash
sudo dnf install dnf-plugins-core createrepo_c
dnf list --showduplicates gitlab-ce
```

从输出中选择一个完整的版本和发行号，填入下面的变量。每次使用空目录制作安装包，避免混入上次下载的版本。

```bash
VERSION_RELEASE='替换为列表中的完整版本和发行号'
mkdir -p bundle/rpms
dnf download --resolve --alldeps --destdir ./bundle/rpms \
  "gitlab-ce-${VERSION_RELEASE}" openssh-server perl
createrepo_c ./bundle/rpms
cd bundle
sha256sum rpms/*.rpm > SHA256SUMS
```

[`--resolve` 会解析依赖，`--alldeps` 会把联网机已安装的依赖也下载下来](https://dnf-plugins-core.readthedocs.io/en/latest/download.html)。这能减少干净系统上缺包的情况。生成仓库元数据后，目标机可以按需选择依赖，避免把目录里的所有 RPM 强制装一遍。

通过批准的介质转移整个 `bundle` 目录。通过独立可信渠道核对清单摘要和软件源签名密钥指纹。随包复制的校验清单可以发现传输损坏，单靠这份清单无法确认发布者身份。

### 在离线机禁用外部源安装

在目标机上按发行版和 GitLab 的签名说明导入并核验对应公钥。进入传入的 `bundle` 目录，先检查文件和签名。

```bash
sha256sum -c SHA256SUMS
rpmkeys --checksig --verbose rpms/*.rpm
```

确认签名有效后执行安装。遇到 `NOKEY` 或签名错误时，先核对密钥和包来源。

```bash
sudo dnf --disablerepo='*' \
  --repofrompath="offline,file://$PWD/rpms" \
  --enablerepo=offline --setopt=offline.gpgcheck=1 \
  install gitlab-ce openssh-server perl
rpm -q gitlab-ce
```

检查事务摘要中的 GitLab 版本和依赖变更，再确认安装。若提示缺少依赖，记录缺失的包名或能力，在联网机补包后重新生成仓库元数据和校验清单。正式部署前，建议用同一份介质在隔离的空白虚拟机上完整安装一次。

## 三、配置 HTTPS 和自定义端口

`external_url` 会影响 GitLab 页面生成的链接和 HTTP 克隆地址。即使服务器本机能通过 `localhost` 访问，开发者复制这样的地址后也会连向自己的电脑。

按 [GitLab 离线部署指南](https://docs.gitlab.com/topics/offline/quick_start_guide/)和 [TLS 配置说明](https://docs.gitlab.com/omnibus/settings/ssl/)，将证书链和私钥放到服务器的受限目录。下面假设当前目录已有内部 CA 签发的证书链和配套私钥。

```bash
sudo install -d -m 0755 /etc/gitlab/ssl
sudo install -m 0644 fullchain.pem /etc/gitlab/ssl/gitlab.example.com.crt
sudo install -m 0600 server.key /etc/gitlab/ssl/gitlab.example.com.key
sudoedit /etc/gitlab/gitlab.rb
```

在配置文件中修改已有条目，避免同一项重复定义。

```ruby
external_url 'https://gitlab.example.com:8443'
letsencrypt['enable'] = false
```

离线环境使用内部签发的证书，需自行安排到期提醒与续签。应用配置并检查监听状态。

```bash
sudo gitlab-ctl reconfigure
sudo gitlab-ctl status
sudo ss -lntp | grep ':8443'
```

如果主机使用 firewalld，先查看活动区域和来源限制。

```bash
sudo firewall-cmd --get-active-zones
sudo firewall-cmd --zone=internal --list-all
```

以下示例假设 `internal` 已绑定到允许访问 GitLab 的内网范围。确认区域符合实际策略后，再开放 HTTPS 端口并分别验证运行时和永久配置。

```bash
sudo firewall-cmd --zone=internal --add-port=8443/tcp
sudo firewall-cmd --permanent --zone=internal --add-port=8443/tcp
sudo firewall-cmd --zone=internal --query-port=8443/tcp
sudo firewall-cmd --permanent --zone=internal --query-port=8443/tcp
```

这里的端口只用于 HTTPS。使用 SSH 克隆时，还需单独确认 SSH 服务、访问策略和页面展示的 SSH 地址。

## 四、从开发机验收

在一台已信任内部 CA 的开发机上执行以下请求。它同时检查域名解析、网络连通性、证书和登录页响应。

```bash
curl --fail --silent --show-error --output /dev/null \
  --write-out '%{http_code}\\n' https://gitlab.example.com:8443/users/sign_in
```

首次使用 Linux 包默认生成的管理员凭据时，可在受控的服务器终端查看 `/etc/gitlab/initial_root_password`。使用 `root` 登录后立即更换密码，为管理员创建个人账户并启用双因素认证。避免将凭据写入工单、截图、命令参数或仓库地址。

用普通开发者账户创建一个带 README 的测试项目，从页面复制 HTTPS 地址，核对域名和端口。以下示例使用虚构的项目路径。

```bash
git clone https://gitlab.example.com:8443/demo/smoke-test.git
cd smoke-test
git switch -c verify-install
git commit --allow-empty -m "Verify GitLab installation"
git push -u origin verify-install
```

回到页面核对新分支和提交 ID。登录成功只能证明页面可用，推送测试还能验证仓库写入、身份认证和项目授权。

## 五、日常维护与故障定位

| 场景 | 命令 |
| --- | --- |
| 查看各组件状态 | `sudo gitlab-ctl status` |
| 启动或停止整套服务 | `sudo gitlab-ctl start` 或 `sudo gitlab-ctl stop` |
| 修改 gitlab.rb 后应用配置 | `sudo gitlab-ctl reconfigure` |
| 跟踪入口请求 | `sudo gitlab-ctl tail nginx` |
| 检查应用进程 | `sudo gitlab-ctl tail puma` |
| 执行应用自检 | `sudo gitlab-rake gitlab:check SANITIZE=true` |

遇到访问异常，可以按请求经过的顺序缩小范围。

- **连接超时**。先在开发机核对 DNS，再到服务器检查监听端口、网卡所属防火墙区域和网络访问策略。
- **证书验证失败**。检查访问域名是否在证书的 SAN 中、服务端是否提供完整证书链、客户端是否信任内部 CA。
- **返回 502**。查看 Puma 状态和日志，结合数据库、Redis 状态以及主机内存判断应用是否完成启动。
- **页面正常但克隆失败**。对比页面生成的地址和实际入口，再检查 Git 客户端的 CA 信任及项目权限。

## 六、把恢复所需的软件包一起保存

离线部署有一个容易忽略的成本。几个月后即使备份文件完整，现场也可能找不到能恢复它的 GitLab 版本。[GitLab 恢复文档](https://docs.gitlab.com/administration/backup_restore/restore_gitlab/)要求目标实例与备份来源的版本完全一致，CE 和 EE 类型也要匹配。

每次升级前建议执行以下操作。

```bash
rpm -q gitlab-ce
sudo gitlab-backup create
sudo gitlab-ctl backup-etc
```

分别保存三类材料。

| 材料 | 存放和验证方式 |
| --- | --- |
| [应用数据备份](https://docs.gitlab.com/administration/backup_restore/backup_gitlab/) | 默认检查 `/var/opt/gitlab/backups/` 下的新归档。使用外部对象存储时另行备份相应数据 |
| [配置备份](https://docs.gitlab.com/omnibus/settings/backups/) | 默认位于 `/etc/gitlab/config_backup/`，包含敏感配置和加密密钥，应加密并与数据备份分开保管 |
| 离线安装介质 | 保存同版本 CE 软件包、依赖、校验清单和系统版本记录，确保在隔离环境中可以重装 |

将备份转存到独立存储后，在与生产隔离的机器上安装同版本 GitLab，恢复配置、密钥与数据。用前面创建的测试仓库核对分支和提交 ID，再做一次克隆和推送，记录从空机到可用的实际耗时。

跨版本升级前，按 [GitLab 升级路径](https://docs.gitlab.com/update/upgrade_paths/)确认必须停留的中间版本，逐个准备离线包。每一步检查后台迁移是否完成，再进入下一步。这样在维护窗口里，即使无法联网，也能明确下一步需要哪些文件、如何验证服务，以及出现问题时可以恢复到哪个版本。
