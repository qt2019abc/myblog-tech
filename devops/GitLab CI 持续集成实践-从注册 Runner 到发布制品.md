# GitLab CI 持续集成实践-从注册 Runner 到发布制品

流水线里的 `cp` 返回成功，发布作业也显示绿色，登录构建服务器却找不到安装包。问题出在哪里？

用 Jenkins 脚本在固定机器上打包时，团队往往约定一个交付目录。把脚本迁移到 GitLab CI，换用 Docker 执行器后，这个目录可能只存在于一次性作业容器中。容器退出后，下一次构建甚至可能被分配到另一台机器。

本文用一个小型命令行工具演示迁移过程。目标是让普通提交都能生成可下载的构建产物，只有符合版本规则的受保护标签才触发发布。已有的 Jenkins 任务可以继续运行，先迁移一个项目，验证交付结果后再逐步推广。

## 一、先确认文件应该存在哪里

GitLab 根据仓库根目录的 `.gitlab-ci.yml` 创建流水线，Runner 领取符合条件的作业，Docker 执行器为各个作业准备容器。本文的两个作业通过 GitLab 传递文件。

```text
推送代码或标签
    ↓
build 生成压缩包和 SHA-256 校验文件
    ↓
GitLab 保存 Job Artifacts，供下载和后续作业使用
    ↓ 仅受保护的 v主版本.次版本.修订号 标签
publish 下载并校验同一批文件
    ↓
Generic Package Registry 按包名和版本保存文件
```

| 需求 | 存放位置 | 使用时机 |
| --- | --- | --- |
| 传递本次构建的压缩包 | Job Artifacts | 下游作业使用同一份构建结果 |
| 减少重复下载依赖 | Cache | 缓存失效时应能重新构建 |
| 按版本号分发安装包 | Generic Package Registry | 使用者按包名和版本下载 |
| 交给只能读取本地目录的旧系统 | 显式挂载的宿主机目录 | 需要固定执行节点并隔离写权限 |

最重要的约定是**只构建一次**。发布作业负责校验和上传，避免在另一个环境里重新构建出内容不同的包。

## 二、安装并注册项目 Runner

准备一台独立的 Linux 构建机，安装 Docker Engine，确认它可以访问 GitLab 和构建镜像源。以下以已按 [官方安装指南](https://docs.gitlab.com/runner/install/linux-repository/)配置好 GitLab Runner 软件源的 Debian 或 Ubuntu 为例。

```bash
sudo apt update
sudo apt install gitlab-runner
sudo systemctl enable --now gitlab-runner
sudo gitlab-runner --version
sudo docker info
```

在项目的 **Settings → CI/CD → Runners** 中创建项目 Runner，给它设置 `linux-docker` 标签。按 [Runner 注册说明](https://docs.gitlab.com/runner/register/)获取认证令牌，在构建机上执行交互式注册。

```bash
sudo gitlab-runner register
```

按提示填写 GitLab 实例的根地址，例如 `https://gitlab.example.com`，随后输入认证令牌，选择 `docker` 执行器，默认镜像填写 `alpine:3.22`。令牌只在受控终端输入，避免写入仓库、脚本或截图。

```bash
sudo gitlab-runner status
sudo gitlab-runner verify
```

前一条命令检查服务，后一条检查注册信息能否连接 GitLab。实际执行权限、镜像拉取和制品上传还要用流水线验证。

系统级安装通常将配置保存在 `/etc/gitlab-runner/config.toml`。排查时重点检查全局并发上限 `concurrent`、执行器 `executor`、默认镜像 `image` 和挂载目录 `volumes`。配置文件含认证信息，分享时只摘录需要讨论的字段。

本例的普通分支和发布作业共用项目 Runner，因此它需要能接收普通分支任务。正式发布需要独立执行环境时，可以为发布作业指定另一个标签，绑定只运行受保护引用的专用 Runner。详见 [Runner 访问控制](https://docs.gitlab.com/ci/runners/configure_runners/)。

## 三、准备一个可验证的构建脚本

在仓库里新增 `src/hello.sh`，用它代替实际项目的可执行文件。

```sh
#!/bin/sh
echo "hello from CI"
```

再创建 `ci/build.sh`。脚本把本次提交的完整 SHA 写入包内，下载后可以核对它来自哪次提交。

```sh
#!/bin/sh
set -eu
mkdir -p staging dist
cp src/hello.sh staging/hello
chmod 755 staging/hello
printf '%s\n' "${CI_COMMIT_SHA:?}" > staging/REVISION
tar -czf dist/hello.tar.gz -C staging hello REVISION
cd dist
sha256sum hello.tar.gz > hello.tar.gz.sha256
```

注意最后两行的工作目录。校验文件中记录的是 `hello.tar.gz`，下载者把两个文件放进同一目录就能直接校验，无需重建 CI 工作区的目录结构。

## 四、编写两阶段流水线

先确认项目已启用 Package Registry，并在项目中配置受保护标签规则 `v*`，限制可创建发布标签的成员。以下示例使用公共镜像，离线环境需要提前将镜像同步到内网仓库并替换镜像名。

将以下内容保存为仓库根目录的 `.gitlab-ci.yml`。

```yaml
stages:
  - build
  - publish

default:
  tags:
    - linux-docker

build:
  stage: build
  image: alpine:3.22
  script:
    - sh ci/build.sh
  artifacts:
    name: "hello-$CI_COMMIT_SHORT_SHA"
    expire_in: 7 days
    paths:
      - dist/hello.tar.gz
      - dist/hello.tar.gz.sha256

publish:
  stage: publish
  image:
    name: curlimages/curl:8.14.1
    entrypoint: [""]
  needs:
    - job: build
      artifacts: true
  rules:
    - if: '$CI_COMMIT_TAG =~ /^v[0-9]+\.[0-9]+\.[0-9]+$/ && $CI_COMMIT_REF_PROTECTED == "true"'
  script:
    - |
      set -eu
      cd dist
      sha256sum -c hello.tar.gz.sha256
      version="${CI_COMMIT_TAG#v}"
      base="${CI_API_V4_URL}/projects/${CI_PROJECT_ID}/packages/generic/hello/${version}"
      for file in hello.tar.gz hello.tar.gz.sha256; do
        curl --fail --silent --show-error \
          --header "JOB-TOKEN: ${CI_JOB_TOKEN}" \
          --upload-file "$file" "${base}/${file}"
      done
```

这里有三个决定交付结果的细节。

1. **文件来源**。`needs` 指定从本次流水线的 `build` 作业下载[构建制品](https://docs.gitlab.com/ci/jobs/job_artifacts/)。即使发布作业换了机器，仍然能在工作目录下找到 `dist/`。
2. **发布条件**。Runner 标签 `linux-docker` 决定谁可以执行作业，Git 标签 `v1.2.3` 决定发布哪个版本。规则还会检查该引用是否受保护。普通分支、未保护标签和预发布标签都不会创建这个发布作业。
3. **认证和版本**。发布作业使用 GitLab 提供的临时变量 `CI_JOB_TOKEN` 调用[通用软件包 API](https://docs.gitlab.com/user/packages/generic_packages/)，去掉标签开头的 `v` 后，包名为 `hello`，版本号为 `1.2.3`。无需将个人访问令牌写进 YAML。

两个文件通过两次 HTTP 请求上传。如果第二次失败，制品库可能已经存在压缩包。重试前先检查该版本已有的文件及项目的重复包策略，确认两个文件都能下载且校验通过，再通知使用方。

## 五、用一次普通提交和一次标签发布验收

先在 GitLab 的 Pipeline Editor 中校验 YAML。推送测试分支，确认流水线只有构建作业。下载并解压作业制品，在其中的 `dist` 目录执行以下命令。

```bash
sha256sum -c hello.tar.gz.sha256
tar -xzf hello.tar.gz
cat REVISION
./hello
```

校验结果应为 `OK`，`REVISION` 应与流水线对应的提交 SHA 一致，程序输出 `hello from CI`。

然后在测试项目中，由有权限的成员给同一个提交创建一个尚未使用的受保护版本标签，例如 `v1.2.3`。标签流水线会重新运行构建，再发布该次构建的产物。进入 **Package Registry**，下载该版本下的两个文件，在空目录中重复上述检查。

若要验证发布前后字节完全一致，应比较**标签流水线**的构建制品与制品库文件。即使两条流水线使用相同提交，归档中的文件时间戳也可能导致压缩包哈希不同。

## 六、几个容易误判的故障

| 现象 | 优先检查 |
| --- | --- |
| 作业一直处于 Pending | Runner 是否在线、是否具备作业要求的全部标签、是否限制了受保护引用 |
| 注册验证通过，构建仍然失败 | Docker 服务、镜像拉取权限和构建容器对 GitLab 的网络连通性 |
| 构建成功却没有制品 | 查看上传日志，确认 `artifacts.paths` 相对于项目根目录，且匹配实际文件 |
| 标签推送后没有发布作业 | 检查标签格式和保护规则，确认流水线由标签触发 |
| 上传返回 403 | 核对项目制品库设置、触发用户权限和作业令牌的访问范围 |
| 复制成功但宿主机没有文件 | 检查实际执行节点及 Docker 挂载，确认写入的目录与宿主机路径对应 |

最后一种情况正是文章开头的问题。假设旧系统只能读取某台主机的交付目录，可以在专用 Runner 的 `[runners.docker]` 配置中，将宿主机目录映射到容器内的 `/export`。例如在现有 `volumes` 列表中追加 `"/srv/ci-export:/export:rw"`，保留原有挂载。具体语法见 [Docker 执行器文档](https://docs.gitlab.com/runner/executors/docker/)。

挂载会让该 Runner 上的作业获得相应目录的写权限。应限制可用项目和引用，避免让普通分支共用这个发布节点。验收时用唯一的流水线 ID 建立子目录，在宿主机上独立校验文件。这样既能发现目录映射错误，也能避免并发发布互相覆盖。

## 结语

迁移构建脚本时，先列清楚每个文件由谁生成、需要保留多久、最终由谁读取。把编译打包保留在仓库脚本中，把调度、文件传递和发布权限交给 GitLab CI，就能分开验证构建是否成功、交付是否完整，以及发布版本能否追溯到源代码。
