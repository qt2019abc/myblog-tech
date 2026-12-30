# Oracle Database 19c 单机静默安装、19.22 补丁与建库验证

安装器报告成功，SQL*Plus 能启动，监听却提示 `The listener supports no services`。再用本机管理员登录，看到的又是 `Connected to an idle instance`。究竟是哪一步出了问题？

先看响应文件。选择 `INSTALL_DB_SWONLY` 时，安装器只部署数据库软件。此时可以检查 Oracle Home 和补丁清单，业务连接还要等到建库、打开可插拔数据库并完成服务注册后才能验证。

本文在一台全新的 Linux 主机上复现 **19.3 基础镜像 → 19.22 数据库 RU → 本机监听 → 可选建库** 的流程。只交付软件和监听时，完成第五节即可。要交付可登录的数据库，请继续完成第六、七节。

## 一、确定环境和安装介质

示例选用 Oracle Linux 7.9 x86-64、企业版（EE）、单实例和本地文件系统，不涉及 ASM、RAC 或已有数据库升级。这个版本组合用于复现实验或匹配已有环境。新部署请先确认授权、操作系统支持周期和安全补丁基线。EL8、EL9 的安装前提可能不同，例如部分平台须在安装时使用 `-applyRU`，请按 [Oracle 19c 发行说明](https://docs.oracle.com/cd/F19136_01/rnrdm/database-release-notes.pdf#page=27) 单独制定步骤。

准备两套终端，分别使用 `root` 和 `oracle`。命令按小节顺序执行，检查结果符合预期后再继续。本文使用 Bash，配置文件段落均注明了写入位置。

| 项目 | 示例值 |
| --- | --- |
| 实验机资源 | 2 vCPU、8 GB 内存、8 GB 交换空间 |
| 文件系统 | `/u01` 建议预留 80 GB 可用空间，`/tmp` 至少 1 GB，备份另计 |
| 中央清单 | `/u01/app/oraInventory` |
| ORACLE_BASE | `/u01/app/oracle` |
| ORACLE_HOME | `/u01/app/oracle/product/19.0.0/dbhome_1` |
| 实例与服务 | SID 为 `orcl`，业务 PDB 为 `orclpdb`，本机 TCP 端口 1521 |

从 [Oracle 数据库软件下载页](https://www.oracle.com/database/technologies/oracle19c-linux-downloads.html) 和 [My Oracle Support](https://support.oracle.com/) 获取授权介质。将以下三个文件暂存到服务器的 `/var/tmp/oracle-media`，逐个核对平台和下载页提供的校验值。

| 文件 | 用途 |
| --- | --- |
| `LINUX.X64_193000_db_home.zip` | 19.3 数据库软件镜像，直接解压到最终 Home |
| `p6880880_190000_Linux-x86-64.zip` | 适用于 19c 的 OPatch 工具，实际版本须满足 RU 的 README |
| `p35940989_190000_Linux-x86-64.zip` | 19.22 GI RU 组合包，本例只取其中的数据库 RU `35943157` |

如果下载的是独立 DB RU `35943157`，第四节直接进入独立包解压后的 `35943157` 目录。单机数据库 Home 不需要应用整个 GI 组合包。

## 二、准备主机（root）

### 检查系统、存储和已有安装

```bash
cat /etc/oracle-release
uname -rm
hostname -f
getent hosts "$(hostname -f)"
free -h
swapon --show
df -h /u01 /tmp /dev/shm
findmnt -T /u01
findmnt -T /tmp
id oracle
if [ -f /etc/oraInst.loc ]; then cat /etc/oraInst.loc; fi
```

确认主机名能解析到本机计划地址，架构为 `x86_64`，目标文件系统允许执行程序。新机上 `id oracle` 可能报告用户不存在。若发现已有中央清单、数据库进程或旧软件目录，应先核实归属，尤其不要覆盖 `/etc/oraInst.loc` 或清空已有清单。

### 安装依赖并核对账号

示例使用 [Oracle 官方预安装 RPM](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwlin/installing-oracle-linux-with-public-yum-repository-support.html) 创建软件账号、安装依赖并配置内核参数与资源限制。离线环境先准备含此 RPM 和完整依赖的同版本内网 yum 仓库。只挂载系统 DVD 时，先确认它包含所需包。

```bash
yum repolist
yum install -y oracle-database-preinstall-19c unzip psmisc glibc-devel.x86_64
id oracle
getent group oinstall dba oper
command -v fuser
rpm -qf /usr/lib64/crti.o /usr/lib64/libc_nonshared.a
sysctl fs.aio-max-nr fs.file-max kernel.sem kernel.shmmax kernel.shmall
su - oracle -c 'ulimit -Sa; ulimit -Ha'
```

确认 `oracle` 的主组为 `oinstall`，附加组含 `dba` 和 `oper`。若仅缺少 `oper` 组或其成员关系，在这台新机上按需补齐，再重新登录。

```bash
getent group oper || groupadd oper
usermod -aG oper oracle
id oracle
```

核对 [内核参数](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwlin/minimum-parameter-settings-for-installation.html) 和 [用户资源限制](https://docs.oracle.com/en/database/oracle/oracle-database/19/cwlin/checking-resource-limits-for-oracle-software-installation-users.html)。例如 `nofile` 软限制至少 1024、硬限制至少 65536。共享内存和锁定内存要结合物理内存与 HugePages 规划。若预安装包提示重启，先按要求完成并复查。

### 分配目录并交接介质

以下命令仅用于全新目录。确认 `/u01` 已按计划挂载后执行。

```bash
install -d -o oracle -g oinstall -m 0755 /u01/app
install -d -o oracle -g oinstall -m 0770 /u01/app/oraInventory
install -d -o oracle -g oinstall -m 0750 /u01/app/oracle /u01/media
install -o oracle -g oinstall -m 0640 /var/tmp/oracle-media/*.zip /u01/media/
su - oracle
```

## 三、静默安装 19.3 软件

### 配置环境并展开镜像（oracle）

将下列变量合并到 `~/.bash_profile`，保留已有的登录初始化逻辑。目录名中的 `19.0.0` 是软件目录命名约定，打补丁后无需改名。

```bash
export ORACLE_BASE=/u01/app/oracle
export ORACLE_HOME=$ORACLE_BASE/product/19.0.0/dbhome_1
export ORACLE_SID=orcl
export PATH=$ORACLE_HOME/bin:$PATH
```

在登录终端加载配置并核对目录。

```bash
source ~/.bash_profile
whoami
echo "$ORACLE_HOME"
cd /u01/media
sha256sum *.zip
mkdir -p "$ORACLE_HOME"
ls -A "$ORACLE_HOME"
test -w "$ORACLE_HOME" && echo writable
```

确认身份为 `oracle`、介质校验值正确、Home 为空且可写。解压后应能在 Home 顶层看到 `runInstaller`。

```bash
unzip /u01/media/LINUX.X64_193000_db_home.zip -d "$ORACLE_HOME"
cd "$ORACLE_HOME"
ls -l runInstaller install/response/db_install.rsp
cp -i install/response/db_install.rsp "$HOME/db_install.rsp"
chmod 600 "$HOME/db_install.rsp"
vi "$HOME/db_install.rsp"
```

### 填写响应文件（oracle）

按 [Oracle 响应文件说明](https://docs.oracle.com/en/database/oracle/oracle-database/19/ladbi/response-files.html) 修改复制出的模板。替换同名字段，每个键只保留一项。路径使用绝对值，保留模板原有的版本声明。

```properties
oracle.install.responseFileVersion=/oracle/install/rspfmt_dbinstall_response_schema_v19.0.0
oracle.install.option=INSTALL_DB_SWONLY
UNIX_GROUP_NAME=oinstall
INVENTORY_LOCATION=/u01/app/oraInventory
ORACLE_HOME=/u01/app/oracle/product/19.0.0/dbhome_1
ORACLE_BASE=/u01/app/oracle
oracle.install.db.InstallEdition=EE
oracle.install.db.OSDBA_GROUP=dba
oracle.install.db.OSOPER_GROUP=oper
oracle.install.db.OSBACKUPDBA_GROUP=dba
oracle.install.db.OSDGDBA_GROUP=dba
oracle.install.db.OSKMDBA_GROUP=dba
oracle.install.db.OSRACDBA_GROUP=dba
oracle.install.db.rootconfig.executeRootScript=false
```

实验环境把多个管理角色映射给 `dba`。生产环境应根据备份、容灾、密钥管理等职责分组授权。这里选择手工执行特权脚本，响应文件中无需写入管理员口令。

### 启动安装器（oracle）

```bash
cd "$ORACLE_HOME"
./runInstaller -silent -waitforcompletion -responseFile "$HOME/db_install.rsp"
```

记录安装器输出的日志路径。遇到先决条件警告，先查明具体缺项，避免用 `-ignorePrereqFailure` 跳过检查。等安装器明确提示执行脚本后，再切换到 root 终端。

### 执行特权脚本（root）

首次安装一般需要按顺序运行下面两个脚本。以本次安装器输出的路径和清单为准，每个脚本执行成功后再运行下一个。

```bash
/u01/app/oraInventory/orainstRoot.sh
/u01/app/oracle/product/19.0.0/dbhome_1/root.sh
cat /etc/oraInst.loc
```

确认 `inventory_loc` 指向 `/u01/app/oraInventory`，安装器报告软件安装成功。回到 oracle 终端，确认清单能识别本次安装的 Home。

```bash
"$ORACLE_HOME/OPatch/opatch" lsinventory
"$ORACLE_HOME/bin/sqlplus" -V
```

## 四、更新 OPatch 并应用 19.22 RU（oracle）

先阅读补丁 README，确认 OPatch 最低版本、空间要求和回退方法。以下步骤适用于刚安装完 19.3 软件、尚未建库或启动监听的环境。确认没有进程使用目标 Home，将软件目录、中央清单和 `/etc/oraInst.loc` 备份到独立位置，记录恢复路径。

### 替换补丁工具

```bash
cd "$ORACLE_HOME"
OPatch/opatch version
mv OPatch "/u01/media/OPatch.before.$(date +%Y%m%d%H%M%S)"
unzip /u01/media/p6880880_190000_Linux-x86-64.zip -d "$ORACLE_HOME"
OPatch/opatch version
OPatch/opatch lsinventory
```

检查新工具版本和清单中的 Oracle Home。若解压失败，保留错误日志，移开不完整的工具目录后再恢复原工具。恢复旧 OPatch 只能恢复工具本身，无法撤销已应用的 RU。

### 解压并预检数据库子补丁

```bash
cd /u01/media
unzip p35940989_190000_Linux-x86-64.zip
cd /u01/media/35940989/35943157
pwd
"$ORACLE_HOME/OPatch/opatch" prereq CheckConflictAgainstOHWithDetail -ph ./
"$ORACLE_HOME/OPatch/opatch" prereq CheckSystemSpace -ph ./
```

确认当前目录最后一级为 `35943157`，冲突和空间检查均通过。若有冲突，按 README 查明补丁覆盖关系后处理。保持在同一子目录，执行以下命令并按提示确认。

```bash
"$ORACLE_HOME/OPatch/opatch" apply
"$ORACLE_HOME/OPatch/opatch" lspatches
"$ORACLE_HOME/OPatch/opatch" lsinventory
"$ORACLE_HOME/bin/sqlplus" -V
```

**补丁验收看目标 Home 的清单。** 确认操作返回 `OPatch succeeded`，清单含 `35943157` 和 Database Release Update 19.22。SQL*Plus 的 Version 行应显示 `19.22.0.0.0`。工具版本、目录名和监听器横幅均不能单独证明 RU 已生效。

## 五、启动本机监听并验收软件（oracle）

```bash
echo "${TNS_ADMIN:-$ORACLE_HOME/network/admin}"
ss -lnt | grep ':1521'
lsnrctl status LISTENER
```

新机首次启动前通常没有监听。若端口已占用或存在其他监听，先核实其归属。本例假设未设置 `TNS_ADMIN`。在 `$ORACLE_HOME/network/admin/listener.ora` 中配置以下内容，已有文件先备份并检查。

```text
LISTENER =
  (DESCRIPTION_LIST =
    (DESCRIPTION =
      (ADDRESS = (PROTOCOL = TCP)(HOST = localhost)(PORT = 1521))
    )
  )
```

```bash
lsnrctl start LISTENER
lsnrctl status LISTENER
lsnrctl services LISTENER
sqlplus / as sysdba
```

SQL*Plus 登录后输入 `EXIT` 回到 Shell。此处可以按下表决定是否交付。

| 检查项 | 仅安装软件时的预期 |
| --- | --- |
| 安装器和特权脚本 | 成功完成，日志路径已记录 |
| OPatch | 当前 Home 的清单包含数据库 RU 35943157 |
| 监听 | 参数文件正确，TCP 端点为 localhost:1521 |
| 服务注册 | 尚未建库时允许显示 `The listener supports no services` |
| 本机操作系统认证 | 尚未建库时可显示 `Connected to an idle instance` |

本机 `/ as sysdba` 连接不经过 TCP 监听。此时查询实例视图可能出现 `ORA-01034`。如果交付范围只有软件，到这里即可结束。若要求数据库可用，继续建库，单独验证实例和网络服务。

## 六、首次建库与 SQL 补丁检查（可选，oracle）

### 确认没有同名数据库

```bash
echo "$ORACLE_SID"
ps -ef | grep '[o]ra_pmon_'
if [ -r /etc/oratab ]; then grep -i '^orcl:' /etc/oratab; fi
ls -la "$ORACLE_HOME/dbs"
ls -l "$ORACLE_HOME/assistants/dbca/templates/General_Purpose.dbc"
mkdir -p "$ORACLE_BASE/oradata"
ls -la "$ORACLE_BASE/oradata"
df -h "$ORACLE_BASE/oradata" /dev/shm
```

没有 PMON 进程也可能只是旧库已关闭。检查登记项、参数文件及数据目录，发现已有数据库或上次建库残留时先停下核实。此处要求数据目录为空且可写，实验建议至少预留 20 GB。

### 使用 DBCA 创建 CDB 和一个 PDB

以下 [DBCA 建库](https://docs.oracle.com/en/database/oracle/oracle-database/19/admin/creating-and-configuring-an-oracle-database.html)命令只执行一次。示例在 8 GB 独立实验机上给数据库分配 3072 MB，按提示交互输入 SYS、SYSTEM 和 PDB 管理员口令，不将口令写入命令历史。

```bash
"$ORACLE_HOME/bin/dbca" -silent -createDatabase \
  -templateName General_Purpose.dbc \
  -gdbname orcl -sid orcl -databaseConfigType SINGLE \
  -createAsContainerDatabase true -numberOfPDBs 1 -pdbName orclpdb \
  -characterSet AL32UTF8 -nationalCharacterSet AL16UTF16 \
  -storageType FS -datafileDestination "$ORACLE_BASE/oradata" \
  -memoryMgmtType AUTO_SGA -totalMemory 3072 \
  -emConfiguration NONE
echo "DBCA exit code: $?"
```

确认 DBCA 报告完成并记录日志。若失败，先查看 `$ORACLE_BASE/cfgtoollogs/dbca/orcl/` 和实际输出提示，避免在已有部分数据文件时直接重复建库。

### 验证实例和容器

运行 `sqlplus / as sysdba`，在 SQL 提示符下执行以下命令。

```sql
SHOW CON_NAME
SELECT instance_name, status, version_full FROM v$instance;
SELECT name, cdb, open_mode FROM v$database;
SHOW PDBS
```

预期当前位置为 `CDB$ROOT`，实例为 `OPEN`，版本为 `19.22.0.0.0`，数据库为 `READ WRITE` 且 CDB 为 `YES`。`PDB$SEED` 显示 `READ ONLY` 属正常。仅在 `ORCLPDB` 为 `MOUNTED` 时执行 `ALTER PLUGGABLE DATABASE orclpdb OPEN;`。

确认业务 PDB 为 `READ WRITE` 后，在根容器执行以下命令。

```sql
ALTER PLUGGABLE DATABASE orclpdb SAVE STATE;
ALTER SYSTEM REGISTER;
SHOW PDBS
SELECT con_id, action, status, action_time
FROM cdb_registry_sqlpatch
WHERE patch_id = 35943157
ORDER BY con_id, action_time;
EXIT
```

`SAVE STATE` 保存 CDB 下次启动时 PDB 的打开状态。主机重启后自动启动实例还需单独配置。

对照容器编号，确认根容器和业务 PDB 中该补丁最后一次操作为 `APPLY` 且状态为 `SUCCESS`。若记录缺失或失败，核对 DBCA 日志和二进制清单，确认目标 PDB 已打开，按 RU README 要求执行 `"$ORACLE_HOME/OPatch/datapatch" -verbose` 并重新查询。仅安装软件时没有数据库可执行此步骤。

## 七、通过监听实际连接 PDB

回到 Linux 终端，用 `lsnrctl services LISTENER` 查看实际服务名，确认对应实例状态为 `READY`。如果服务名带域后缀，使用完整名称替换示例中的 `orclpdb`。

```bash
sqlplus -L pdbadmin@//localhost:1521/orclpdb
```

输入建库时设置的 PDB 管理员口令，登录后执行以下 SQL。

```sql
SHOW CON_NAME
SELECT SYS_CONTEXT('USERENV','SERVICE_NAME') AS service_name FROM dual;
SELECT 1 FROM dual;
EXIT
```

确认容器为 `ORCLPDB`、服务名与监听输出一致、最后一条查询返回 `1`。至此已验证本机 TCP 登录和查询。

若需远程访问，保留本机端点，在同一个 `DESCRIPTION` 内增加一行 `(ADDRESS = (PROTOCOL = TCP)(HOST = db.example.com)(PORT = 1521))`。先将示例域名换成解析到服务器业务网卡的实际名称。确认客户端能解析并到达该地址，防火墙仅对批准的来源开放相应 TCP 端口。在维护窗口重启该监听，重新执行 `ALTER SYSTEM REGISTER;` 并检查服务。最后从客户端用获授权的测试账号连接实际地址，重复以上查询。

## 八、安装过程中容易误判的错误

| 现象 | 定位和处理 |
| --- | --- |
| `ins_rdbms.mk` 或 `libasmclntsh19.ohso` 失败 | 从安装日志向前查找第一条 `ld: cannot find`。若缺少 `crti.o` 或 `libc_nonshared.a`，核对匹配版本的 `glibc-devel.x86_64`，用 `rpm -V glibc-devel.x86_64` 验证文件完整性 |
| `INS-13014` | 逐项检查安装器报告的依赖、资源和内核参数，修复后重跑检查 |
| `INS-32035` | 核对 `/etc/oraInst.loc`、清单目录权限和并发安装会话。已有清单须复用，保留失败日志，不要清空目录 |
| OPatch 找不到 `fuser` | 由 root 安装 `psmisc`，确认 oracle 用户能运行 `command -v fuser` |
| `DBT-07505` | 核对 `type -a dbca lsnrctl` 和 `TNS_ADMIN`。本例复用现有监听，未显式传入 `-listeners LISTENER` |
| 建库后 `ORA-01034` | 核对 SID、Home、实例进程和 DBCA 完成记录，先排除连错实例 |
| `ORA-12543` | 从客户端检查名称解析、路由和网卡可达性，再核对监听端点和防火墙 |
| `ORA-12514` | 检查 PDB 打开状态、服务全名及监听注册情况 |

一个常见的注册问题是监听只绑定 `localhost`，而实例尝试向主机名对应的网卡地址注册。确认两者确实不一致后，在根容器以 SYSDBA 记录原值，并做一次内存级测试。

```sql
SHOW PARAMETER local_listener
ALTER SYSTEM SET LOCAL_LISTENER='(ADDRESS=(PROTOCOL=TCP)(HOST=localhost)(PORT=1521))' SCOPE=MEMORY;
ALTER SYSTEM REGISTER;
EXIT
```

再次执行 `lsnrctl services LISTENER`。若服务变为 `READY`，按实际网络规划和参数文件类型决定是否持久化。交付时分别保存软件清单、监听端点、实例状态和 PDB 查询结果，标明哪些项目已经实际验证。
