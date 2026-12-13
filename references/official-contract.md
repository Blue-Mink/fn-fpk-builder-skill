# fnOS FPK 官方契约

本页是实现和审查 fnOS 应用包时的规范基线。除特别标注为“实测”外，内容均来自飞牛开发者文档。官方文档与本页冲突时，以官方最新文档为准；运行设备的偶然目录、旧版工具帮助或某个项目的做法不能覆盖官方契约。

## 目录

- [来源与适用范围](#来源与适用范围)
- [包目录和安装目录](#包目录和安装目录)
- [Manifest](#manifest)
- [生命周期和状态码](#生命周期和状态码)
- [环境变量、权限与资源](#环境变量权限与资源)
- [用户入口](#用户入口)
- [向导、依赖和运行时](#向导依赖和运行时)
- [图标与发布检查](#图标与发布检查)
- [CLI 契约](#cli-契约)
- [实测的 FPK 容器结构](#实测的-fpk-容器结构)

## 来源与适用范围

官方机器可读版本：

- `https://developer.fnnas.com/llms-full.txt`
- `https://developer.fnnas.com/llms.txt`

需要同时核对官方文档源码的开发者，可以通过 `FNNAS_DOCS_ROOT` 指向自己的本地文档仓库；Skill 只记录仓库内相对路径，不记录个人文件系统位置。

重点原文：

- `docs/core-concepts/framework.md`
- `docs/core-concepts/manifest.md`
- `docs/core-concepts/environment-variables.md`
- `docs/core-concepts/privilege.md`
- `docs/core-concepts/resource.md`
- `docs/core-concepts/app-entry.md`
- `docs/core-concepts/gateway-registration.md`
- `docs/faq.md` / `docs/ai-guide`
- `docs/core-concepts/wizard.md`
- `docs/core-concepts/dependency.md`
- `docs/core-concepts/runtime.md`
- `docs/core-concepts/icon.md`
- `docs/cli/fnpack.md`
- `docs/cli/appcentercli.md`

## 包目录和安装目录

fnpack 项目至少包含：

```text
app/
cmd/
config/
  privilege
  resource
wizard/
manifest
ICON.PNG
ICON_256.PNG
```

声明 `desktop_uidir` 时，`app/{desktop_uidir}/` 必须存在。UI 目录通常是 `app/ui/`，包含 `config` 与 `images/`；旧包可能还有 `index.cgi`，该方案已于 2026-12-02 移除。

安装后使用 `/var/apps/{appname}` 作为稳定入口：

```text
/var/apps/{appname}/target  -> 实际应用文件
/var/apps/{appname}/etc     -> 持久配置
/var/apps/{appname}/var     -> 持久运行数据
/var/apps/{appname}/tmp     -> 临时数据
/var/apps/{appname}/home    -> 应用用户数据
/var/apps/{appname}/meta    -> 元数据目录（TRIM_PKGMETA；设备观测，cmd/ 与 wizard/ 也在 /var/apps/{appname} 这一层）
/var/apps/{appname}/...     -> 系统为已声明共享目录建立访问链接
```

官方页面分别出现过 `share/` 与 `shares/` 表述；应用不要依赖该拼写差异。共享数据优先使用 `TRIM_DATA_SHARE_PATHS`，普通应用路径优先使用其他 `TRIM_*` 变量。不要把 `/volN/@appcenter`、`/usr/local/apps/@appcenter` 等某台设备上的物理位置写入应用逻辑。

## Manifest

基础字段：

- `appname`：稳定且唯一的应用 ID。当前实机 appcenter 约束长度为 3–32；官方文档未明确写出该限制，因此将它标记为设备观测约束并在目标设备复核。
- `version`：应用版本。
- `display_name`：用户可见名称。
- `desc`：应用描述，**官方允许包含 HTML**。
- `source`：第三方应用使用 `thirdparty`。
- `maintainer`、`maintainer_url`：维护者信息。
- `distributor`、`distributor_url`：发布者与维护者不同时填写。

兼容和平台字段：

- `platform=x86`：x86 设备。
- `platform=arm`：ARM 设备。
- `platform=all`：仅用于不包含特定架构二进制的包。
- `os_min_version`、`os_max_version`：只声明真实测试过的范围。
- 使用**统一网关**的应用按官方样例声明 `os_min_version`（国内版 Native 样例写 `1.1.3100`，含义是「本应用使用统一网关，需要的最低系统版本」）；漏写会让旧系统装上但入口不可用，且容易误判成网关配置错。
- 旧 `arch` 字段已经废弃，不应再生成。

运行和入口字段：

- `ctl_stop=true|false`：是否显示启动、停止及状态控制。
- `service_port`：服务端口。**fnOS 1.2.1200+ 支持多个端口与向导变量**（如 `${wizard_http_port},${wizard_https_port}`），使用这些能力须声明 `os_min_version=1.2.1200`。
- `checkport=true|false`：启动前是否检查端口，**官方默认 `true`**。**入口/守护常驻型应用必须 `false`**：这类应用的端口按设计 7×24 在线，`true` 会让「停用后再启用」必然失败——`appcenter-cli start` 报 `error code 11000`，journal 里是 `APP_START_FAILED_PORT_USAGE PORT_USAGE:<port>`，随后被判 `APP_CRASH`（虚拟机应用样例实测，改 `false` 后停用/启用彻底可用）。
- `version`：应用版本。官方示例允许 `1.0.0` 与 `2.1.3-beta`；**新版 fnpack 要求 `x.y.z` 三段式**，两段（如 `18.2`）会被拒（1.2.3 接受两段）。为兼容两套工具链，发布统一用三段式。
- `desktop_uidir`：相对于 `app/` 的 UI 目录，默认 `ui`。
- `desktop_applaunchname`：应用卡片应打开的入口 ID。
- `disable_authorization_path`：`false`（默认）允许在应用设置里配置授权目录；`true` 隐藏该入口。
- `install_type=root`：安装到系统分区；空值由用户选择存储位置。
- `install_dep_apps`：冒号分隔的直接依赖，可用 `name>version` 声明最低版本。
- `changelog`：面向用户的更新说明。（更新日志页曾写作 `change_log`，但 Manifest 正文与实机解析均为 `changelog`；两份文档拼写不一致，实现以 `changelog` 为准。）
- `micro_app=true|false`：声明为微应用。**用 JS SDK（`@trimjs/web-app`）时必须 `true`**，否则页面不按微应用环境加载、SDK 初始化失败。

解析 manifest 时不要把它直接 `source` 到 shell。值可能有引号、空格或多行内容；解析器应保存原值边界，并对重复字段、缺失字段和非法平台给出明确错误。还要校验系统版本格式与上下限顺序、`name>version` 依赖表达式、1–65535 端口、布尔字段、`install_type` 以及不能逃出 `app/` 的 `desktop_uidir`。

## 生命周期和状态码

`cmd/` 可包含：

- `install_init`、`install_callback`
- `upgrade_init`、`upgrade_callback`（这些是官方包结构名称；本 Skill 的实机更新仍固定执行卸载后安装，不调用原位升级路径）
- **升级期平台可能先停应用、`upgrade_callback` 后再拉起**（官方生命周期文档只写「升级前/升级后」，运行态时序为设备实测/推断）。若将来走原位升级，脚本要按「起点可能在跑也可能已停」写：开始时探测 `status`/pid，结束时用 `status` + 端口自证，不要假设旧进程还活着（陈旧 PID 可能被复用）。
- `uninstall_init`、`uninstall_callback`
- `config_init`、`config_callback`
- `main`

生命周期脚本需要尽量幂等。失败前把简短、可执行的用户提示写入 `TRIM_TEMP_LOGFILE`，同时返回非零状态。

### 卸载到底删了什么（实测按应用类型分裂）

不要在 README 里写"卸载不丢数据"或"卸载会清干净"这类绝对结论——它取决于应用形态与数据落点，且都曾错过：

| 应用形态 | 实测卸载行为 | 应对 |
| --- | --- | --- |
| 虚拟机承载型 | 只 `destroy` + `undefine --nvram`；qcow2 在 libvirt 存储池里，**不会被删**；被删的只有 UEFI 变量文件（缺了从 `/usr/share/OVMF/OVMF_VARS.fd` 复制） | README 写"磁盘保留、重装复用"，并给出彻底清除命令 |
| Docker 承载型 | 平台卸载会连**镜像**一起删 | 需要保留数据卷要在 `resource` 声明共享目录，并提示备份 |
| 某些 native 应用 | 卸载会**清空 `@appconf`**（引擎真正的配置目录，`--cachePath` 指这里），重装后配置全回内置默认 | 升级/换包流程里强制先备份配置目录 |

另外：卸载向导若没有传"删除数据"字段，生命周期脚本里那段删除分支就永远不会执行——写脚本时不要把希望寄托在一个包里根本不存在的向导字段上。

`cmd/main` 接收 `start`、`stop`、`status`：

- `start`/`stop` 成功返回 `0`，失败返回 `1`。
- `status` 返回 `0` 表示运行中，返回 `3` 表示未运行。
- 不认识的动作返回 `1`。

状态检查应验证真正代表可用性的进程、PID 或容器，而不是无条件返回成功。PID 文件需要防止陈旧 PID 和 PID 复用误判。

### 实测修正：平台实际只回调 `stop`

真机留痕（在 `cmd/main` 里记录 `arg` 与 `ppid`）证明：**点「启用」时平台只轮询 `status`，不会回调 `main start`**。因此两条常见设计都不成立，必须避开：

- 「停用期间让 `status` 返回 3，好让平台回调 `start`」——`start` 永远不会来。
- 停用窗口内 `status` 返回 3 会被判 `APP_CRASH`，之后平台不再补开机，应用卡在异常态。

对**常驻入口型 / 守护型应用**（自己起 systemd 服务、端口长期在线、真正的重活在虚拟机或容器里），实测结论是 `status` 恒返回 `0`，开关机语义交给应用自己的入口页处理；这是对官方契约的**有意偏离**，必须在 README 与发布报告里写明理由与取证依据。完整时序与护栏见 [vm-app-flow.md](vm-app-flow.md#平台生命周期真机语义)。

同类实测：`appcenter-cli start` 对已在运行的应用报 `error 10500`（平台在 install 后已自动 `APP_STARTED`），不是故障，不要重试。

## 环境变量、权限与资源

环境变量全表（官方文档穷举，2026-12-13）：

| 变量 | 含义 |
| --- | --- |
| `TRIM_APPNAME` / `TRIM_APPVER` / `TRIM_OLD_APPVER` | 应用名 / 当前版本 / 升级前版本 |
| `TRIM_APP_STATUS` | 当前操作：`INSTALL`/`START`/`UPGRADE`/`UNINSTALL`/`STOP`/`CONFIG` |
| `TRIM_APPDEST` | 安装目标目录 |
| `TRIM_PKGETC` / `TRIM_PKGVAR` / `TRIM_PKGHOME` | 配置目录 / 运行数据目录 / 应用用户数据目录 |
| `TRIM_PKGTMP` / `TRIM_PKGMETA` | 临时目录 / 元数据目录 |
| `TRIM_APPDEST_VOL` | 安装所在存储空间路径 |
| `TRIM_USERNAME` / `TRIM_GROUPNAME` | 专用应用用户 / 组名 |
| `TRIM_UID` / `TRIM_GID` | 应用用户 UID / GID |
| `TRIM_RUN_USERNAME` / `TRIM_RUN_GROUPNAME` | **当前执行脚本**的用户 / 组（特权脚本里可能与 `TRIM_USERNAME` 不同） |
| `TRIM_RUN_UID` / `TRIM_RUN_GID` | 当前脚本 UID / GID |
| `TRIM_SERVICE_PORT` | `manifest.service_port` |
| `TRIM_DATA_SHARE_PATHS` | `data-share` 声明的共享路径（`:` 分隔） |
| `TRIM_DATA_ACCESSIBLE_PATHS` | 用户已授权可访问路径（`:` 分隔） |
| `TRIM_API_TOKEN` | 调开放 API 的 token（见下方 `api-scope`） |
| `TRIM_TEMP_LOGFILE` | 面向用户的错误信息日志 |
| `TRIM_TEMP_UPGRADE_FOLDER` / `TRIM_PKGINST_TEMP_DIR` / `TRIM_TEMP_TPKFILE` | 升级临时目录 / 安装解压目录 / 应用包解压目录 |
| `TRIM_SYS_VERSION` (+`_MAJOR`/`_MINOR`/`_BUILD`) | 完整系统版本 / 主次构建号 |
| `TRIM_SYS_ARCH` / `TRIM_KERNEL_VERSION` | CPU 架构 / 内核版本 |
| `TRIM_SYS_MACHINE_ID` / `TRIM_SYS_LANGUAGE` | 设备唯一标识 / 系统语言 |
| `TRIM_SYS_TIMEZONE` | 系统时区（如 `Asia/Shanghai`）；1.2.1200+，Compose 可用 `${TRIM_SYS_TIMEZONE}` |

写脚本时优先用这些变量定位目录，不要把 `/vol1/@appdata/...` 之类写死。

权限默认使用专用包用户：

```json
{
  "defaults": {"run-as": "package"},
  "username": "myapp",
  "groupname": "myapp"
}
```

`username`/`groupname` **可省略**：缺省由平台按 `manifest.appname` 生成专用用户/组；只有要与既有数据属主对齐（改名、迁移）时才显式声明，否则改 `appname` 会导致数据属主对不上。

仅在明确需要时加入 `join-groups`。`run-as=root` 应触发高风险提示；若特权仅用于初始化，应在启动长期服务前降权。

`config/resource` 可声明：

- `data-share.shares[]`：由系统创建并通过 **Windows ACL** 授权的共享目录，结构 `{name, permission?}`，`permission.rw[]` / `permission.ro[]` 指定读写与只读共享名。
- `usr-local-linker`：把稳定的接口链接到 `/usr/local`，三段分别为 `{bin[], lib[], etc[]}`。
- `docker-project.projects[]`：`{name, path}`，`path` 相对 `app/`，其中含 `docker-compose.yaml`；**这是官方推荐的 Docker 应用形态**。
- `systemd-unit`：应用自带 systemd 单元时声明（`{}` 即可，Moo / Moo Mate 都是空对象）。
- `port-config`：`{"protocol-file": "<app>.sc"}`，把端口与转发策略交给平台读；协议文件常用 `port_forward="no"` 表示不做端口转发。
- `api-scope`：开放 API scope 列表，官方文档列出 **5 个常用值**：`trim.file.sharedAccess`、`trim.file.userAccess`、`trim.file.userAcl`、`trim.file.path`、`trim.system.getPlatformConfig`（详见 [open-api.md](open-api.md)）。声明后平台在启动时注入 `TRIM_API_TOKEN`；官方文档只定义该 token 用于 `POST /api/v1/trimapp`（Unix Socket `/var/run/trim_open_gateway_apiscope.socket`）。`/app-center/v1/*` 属面板登录态 / daemon socket 通道；平台实现另接受 `trim.app.center`（Moo 实测），但不在开放 API 文档契约内。只声明实际需要的 scope，多写会增加权限面。

只声明应用实际需要的资源，资源名应跨版本稳定。

## 用户入口

端口入口用于独立服务；它不继承 NAS 登录态。入口的 `port` 应与 `manifest.service_port` 及服务监听保持一致。

入口形态（2026-12-02 后）：

- **统一网关**：常驻服务首选，支持登录态透传与 WebSocket。
- **独立端口**：`protocol` + `port` + `url`，不继承登录态，明文 HTTP 必须用 `type=url` 顶层打开。
- **文件关联**：`type=url` + `fileTypes`。
- **CGI**：`/cgi/ThirdParty/<app>/index.cgi` 已从官方文档移除，新包不要使用；仅旧包排查时参考 `entry-and-gateway.md` 的历史说明。

统一网关：

- `gatewayPrefix` 使用 `/app/{appname}` 或其稳定子路径。
- **CGI 入口（`/cgi/ThirdParty/<app>/index.cgi`）已于 2026-12-02 从官方文档移除**；新包不要再用，仅有历史包需要排查。
- `gatewaySocket` 只写 socket 文件名；服务在 `${TRIM_APPDEST}` 创建它。
- 系统验证会话后转发到 Unix Socket；**网关不改写路径**，应用收到的是含 `/app/<appname>` 的完整路径。
- 身份 Header 为 `X-Trim-Userid`、`X-Trim-Isadmin`、`X-Trim-Username`。
- 网关只提供已登录身份，业务权限仍由应用验证。
- HTTP 和 WebSocket 路由都应保持在声明的前缀下。

`app/ui/config` 是 JSON。入口 ID 使用 appname 前缀，并与 `desktop_applaunchname` 对齐。文件打开入口收到的 `path` 查询参数仍是不可信输入。

### 多桌面图标入口（`ui/config` 的 `.url` 表）

一个应用可以在飞牛桌面注册**多个图标入口**：`ui/config` 形如 `{".url": {"<appname>.<EntryID>": {...}, ...}}`，每个键对应桌面一个图标。平台在**安装/升级时自动导入** appcenter 库 `app_service` 表（实测：某三入口应用与某双入口应用均自导入，无需 psql INSERT）；卸载自动删行，重装自动 upsert。

条目字段：`title`、`desc`、`icon`（`images/ICON.PNG` 或 `images/icon_{0}.png`，后者要求 64/256 文件都在）、`type`（`iframe` | `url`）、`protocol` + `port` + `url`、`noDisplay`（`false` 才显示）、`allUsers`、`fileTypes`、`control.accessPerm`。

#### 飞牛 App WebUI 容器（`feature.app`）

`feature.app` 只在**飞牛 App 1.36.0+** 生效，桌面 Web 宿主与更早版本会忽略：

```json
{".url": {"demo.main": {
  "type": "iframe", "protocol": "http", "port": "8080", "url": "/",
  "feature": {"app": {"navigationStyle": "custom",
    "navigationBarTextStyle": "white", "navigationBarBackgroundColor": "111111",
    "statusBarStyle": "default", "backgroundColor": "111111",
    "pageOrientation": "portrait", "desktopMode": "auto", "hideCopyLink": true}}
}}}
```

可选值：`navigationStyle`=`default|custom`；`navigationBarTextStyle`=`auto|black|white`；
`navigationBarBackgroundColor`/`backgroundColor`=`auto|RRGGBB`（**不带 `#`**）；
`statusBarStyle`=`default|hidden`；`pageOrientation`=`auto|portrait|landscape`（平板固定自适应）；
`desktopMode`=`auto|true|false`；`hideCopyLink`=`true|false`。缺省字段用平台默认。

`type=url` + `port`（**字符串**）拼出 `http://${host}:{port}{path}` **顶层打开**（新窗口）；`type=iframe` 在飞牛窗口内嵌。选型要点（2026-09-13 门户类应用实测教训）：

- 目标是**明文 http 服务端口**时**必须用 `type=url` 直连**——用户经 https 访问飞牛桌面时，iframe 内嵌 http 会被按混合内容拦截（症状：入口“局域网打不开”/空白）；顶层导航不受此限制。
- `type=iframe` 适合同源路径（推荐统一网关 `/app/<app>/...`），窗口标题栏跟随页面 `document.title`（同源可读）；跨源 iframe 读不到 title，保持入口 `title`。
- `url` 支持 query（如 `/app/<app>/?apps=1`），参数原样到达应用服务，可用它做“同一服务、不同参数=不同入口”的定制页（例：`?apps=1` 全屏应用图标页）；多入口也**不必各开端口**，同端口不同路径即可（某虚拟机应用的双入口共用同一入口端口的 `/` 与 `/ha` 两条路径）。

安装后核对导入结果：

```bash
psql -h /var/run/postgresql -d appcenter -U postgres -tAc \
  "SELECT s.service_name, s.title, s.url FROM app_service s, app a WHERE a.id=s.app_id AND a.app_name='<appname>'"
```

`fpk.py inspect` 还会静态核对入口与 manifest 是否一致：没有任何 `.url` 条目用到 `service_port`（点开按钮会指向没人监听的端口）、或 `checkport=true` 与常驻入口端口并存（启动前端口检查永远过不去，实测 `error 11000`）都会告警；网关字段也会查（`gatewayPrefix` 必须以 `/app/` 开头、`gatewaySocket` 只能写文件名、两者必须成对、`fileTypes` 必须是数组）；仍使用 `index.cgi` 的旧包会得到“方案已移除”的警告，完整清单见 [entry-and-gateway.md](entry-and-gateway.md)。

停用不会回收这些行：入口是静态桌面条目，与应用进程无关，`appcenter-cli stop` 之后点开入口只会
撞反代失败页。想在停用时隐藏入口，见 `appcenter-state-db-runbook.md` 的「应用停用后桌面入口还在」
（需要 root 生命周期，且写库失败必须静默跳过）。

## 向导、依赖和运行时

四种向导文件为 `install`、`upgrade`、`uninstall`、`config`，内容都是步骤数组
（`[{"stepTitle": "...", "items": [...]}]`）。字段值会作为**同名环境变量**交给生命周期脚本。

- item 通用字段：`type`、`field`、`label`、`initValue`（字符串）、`options`、`rules`、`helpText`；类型为 `text` `password` `radio` `checkbox` `select` `switch` `tips`。
- 自定义字段建议使用 `wizard_` 前缀；不要使用系统保留的 `TRIM_` 前缀。
- `wizard/uninstall` 的 `wizard_delete_data`（`radio`，`false`=保留数据）决定用户能否选择删除数据；**没有这个字段，卸载脚本里的删除分支永远不会执行**——不要在文档里写「卸载一定清空/一定保留」。
- `TRIM_OLD_APPVER` 只在 `upgrade` 生命周期里出现；`config_init` 必须回显**当前真实值**，不能只写死 `initValue`。
- 带卸载向导的应用，CLI `appcenter-cli uninstall` 可能被拒（`code 10150` = 本地应用禁止卸载），改走 daemon socket `POST /rpc/v1/uninstall/task`，请求体 `{"wizard_delete_data": false}`（保留数据）再轮询状态。
- 校验规则（官方列出的常见规则）：`required`、`min`/`max`（长度或数值范围）、`len`（固定长度）、`pattern`（正则），每条可带 `message`。
- `options[]` 元素为 `{label, value}`；`tips` 类型只有 `helpText`、没有 `field`。
- 密钥使用 `password` 类型，但脚本仍不得记录该值。
- UI 校验不是安全边界，生命周期脚本必须再次校验。

`install_dep_apps` 的多个依赖按从右到左的顺序安装和启用，且不会递归补齐嵌套依赖。当前应用直接需要的依赖应全部显式声明。

官方运行时示例包括 `python312`、`nodejs_v22`、`java-21-openjdk`。调用前将对应 `/var/apps/{runtime}/target/bin` 加入 `PATH`，并在干净设备验证依赖确实可安装。

中间件同样通过 `install_dep_apps` 引入，官方给出三种的本机连接约定：

| 中间件 | 声明 | 连接约定 |
| --- | --- | --- |
| Redis | `install_dep_apps=redis` | `127.0.0.1:6379`，建议独立 `db`（示例 `db=1`）与前缀，`max_connections` 自控 |
| MinIO | `install_dep_apps=minio` | `127.0.0.1:9000`，`secure=False`，凭据由应用自己配置（示例中的 access/secret 是占位值） |
| RabbitMQ | `install_dep_apps=rabbitmq` | `127.0.0.1:5672`，`virtual_host="/"`；示例用 `guest/guest` **仅限本机示例，生产必须改** |

文档未提供中间件专用环境变量，端口与凭据需应用自行管理；不要把示例凭据写进正式包。

## 图标与发布检查

- `ICON.PNG`：64×64。
- `ICON_256.PNG`：256×256。
- PNG 或 JPG、sRGB、单文件不超过 1024 KB、完整正方形、视觉主体用**圆角矩形**（不要直角满铺）；64px 下仍需清晰、内容不贴边、不依赖细字。
- **两层口径别混**：官方 64/256 + ≤1024 KB 是**合规下限**；本技能「全槽位铺 ≥512 母版」是**清晰度增强**（桌面磁贴与详情弹窗实际取图），两者不冲突——下限必须满足，高清化不改变合规性。
- 尺寸校验的口径（`fpk.py inspect`）：**小于**官方尺寸判 error（AppCenter 会放大，磁贴发虚）；**大于**官方尺寸记 warn——实测有官方上游包用 192×192、我们自己的包用 256×256 都能正常装机显示，所以不该判失败；非正方形判 error。高清化按下方「图标清晰度：两条取图通道与全槽位高清方案」把全槽位铺成 ≥512（旧「发布仍建议回到 64/256」的做法会让详情弹窗发糊，已废弃）。
- 入口使用 `images/icon_{0}.png` 时，相应 64 和 256 图标必须存在。
- 对深色满底、方形背景明显的应用图标，圆角**必须**用官方 squircle 曲线方式：`icon_fit.py --source <art> --out-root <pkg> --style fnos-squircle`。飞牛官方桌面图标的角是**连续曲率曲线（squircle），不是纯圆弧**——同等半径（约画布宽 24.8%）下纯圆弧会显得“更圆”。2026-09-06 一个深色满底图标先按纯圆弧交付，被以“圆角太圆了”退回，改为 1:1 复刻官方曲线后确认通过（“就这个图标的圆角风格”）。旧的纯圆弧参数（64 `r=20` / 256 `r=80`）仅保留为 legacy `fnos-rounded-dark` 风格，不作为默认。
- 官方角剖面已内置于 `scripts/icon_fit.py`（`OFFICIAL_LEFT_PROFILE_224`：224×224 画布左缘剖面，索引=行 y、值=该行最左不透明 x，覆盖左上与左下角弧；2026-09-06 实测 trim.file-manager / trim.app-center / trim.setting / trim.docker / trim.download-center / trim.resource-manager 六个官方图标剖面完全一致，水平对称性已验证）。预渲染 mask 在 `assets/icon/official-squircle-mask-512.png`，可直接用作 alpha 或对照基准。
- 需要从实机重新提取时（防官方换风格）：官方桌面图标是前端静态资源、不走 serviceicon，地址 `http://<nas>:5666/static/app/icons/trim.file-manager/icon.png?size=256`（实际返回 224×224 满幅 RGBA）。逐行取 `alpha>128` 的最左 x 得左缘剖面，替换 `OFFICIAL_LEFT_PROFILE_224` 即可。
- **源图必须满幅（full-bleed）**：`icon_fit.py` 的 `contain_square()` 用 `thumbnail()` 等比放进画布、**不裁剪**，源图自带的白边或透明边距会原样带进结果，表现为"圆角是对的、整块图案却内缩"。这曾被误判成脚本的内缩 bug。判别与验证法（2026-09-15 复测：满幅 512 纯色方图 + 设备真官方图标 `trim.file-manager` 对照）——`--style fnos-squircle` 的输出与官方左缘剖面**中段行差 0、全行差 ≤1**（LANCZOS 抗锯齿边缘属预期），`x=0` 列不透明行数 `125/256` 与官方 `125/256` 相同，四角 20×20 平均 alpha ≈0。**若你的输出左边距 ≥2px，先量源图的内容包围盒，不要改脚本。**
- 需要一条已实机验收的现成曲线基准时，可直接取验收通过图标的 alpha 通道（`Image.open(x).getchannel("A")`）贴到满幅素材上；技能自带 `assets/icon/official-squircle-mask-512.png`（mode `L`，四角为 0），是同一条官方曲线的 512 版本，可作对照与剖面参照。
- 圆角验证不能只看 alpha 数据，至少做三项：① 左缘剖面与官方剖面逐行对比（LANCZOS 抗锯齿会让首/末行的阈值边缘外扩几像素，属预期；中间行最大差应 ≤2px）；② 轮廓叠加：两图标 alpha 边界分用红/绿描边叠到同一画布，四角应基本重合；③ 从同一张飞牛桌面截图裁出两个磁贴（实际 48px 尺寸放大 ×6）并排目检。
- 圆角处理后同步覆盖根级 `ICON.PNG`、`ICON_256.PNG`，以及 UI 入口图标 `ui/images/icon_64.png`、`ui/images/icon_256.png`、`ui/images/icon_0.png`、`ui/images/icon_0_256.png`（有 GIF 动图版本时同步）；若项目同时维护 `app/ui/images/`，也要同步覆盖，避免源码、payload 和 AppCenter 桌面入口不一致。
- 换图标后必须提醒用户：飞牛桌面图标 URL 带 `Cache-Control: max-age=604800 immutable`（7 天不可变缓存），已缓存设备会继续显示旧图标，需浏览器强刷（Ctrl+Shift+R）或 App 重新登录才可见新版。验证部署时以服务端 `md5sum /vol1/@appcenter/<app>/ui/images/icon_0_256.png` 为准，不要以用户端截图为准。
#### 入口图标：槽位取用（2026-09-23 nginx 取证；2026-11-02 订正）

`app_service.icon` 只有**一个**字段，平台按 `…/xxx_%7B0%7D.png?size=N` 请求，`{0}` 由服务端解析成
**兜底槽位 `icon_0.png`**；入口 `icon` 直接写固定文件名（如 `images/ICON.PNG`，没有 `{0}` 占位）时按该文件取。

- **桌面大图标与应用列表小图标同源**：`{0}` 路径下两者都落在 `icon_0`，小图标发虚先改它。
- **2026-11-02 订正**：`serviceicon/...?size=64|128|256` 会取对应槽位，`size>=512`（或不带 size）**回落 `icon_64`** —— 所以「只改 `icon_0`」覆盖不了全部路径。现行做法是**全槽位铺同一张 ≥512 母版**（见下一节），两条通道一起满足。
- 想“大图标细线条 + 小图标实心”在单图标字段下做不到，只能选一个折中；真要清晰，小图标走实心砖式构图。
- **分辨率不等于观感**：桌面磁贴约 52px，细线 logo 在 52px 下墨量不足仍会「发灰」；把槽位抬到 512 解决的是详情弹窗与高分屏的像素密度，不会自动让 52px 变实——两件事都要做（全槽位 ≥512 + 按显示尺寸加墨量）。
- 实测判据：把成品缩到 52px 后统计**半透明墨像素占比**（`0<alpha<250` 占全部墨像素）。细线 logo ≈75~80% ⇒ 肉眼
  “发灰/虚”；实心砖 ≈6.5%。对照实验里 64×64 的第三方图标比 512×512 的细线 logo 看起来更清晰。
- **已实测无效的杠杆**：源图 alpha 硬边化、降低原生分辨率、预锐化、alpha gamma 偏置、加低对比底衬。
  唯一有效的是在显示尺寸下增加墨量——按各槽位**重新绘制**并加粗笔画（或把环/镜片填实），不要缩放母版。
- 这四条不用靠人记：`scripts/fpk.py inspect` 对项目树和最终包都会核对——`{0}` 兜底槽缺失、字面 `icon` 路径不存在、
  `icon` 路径越出 ui 目录、`desktop_applaunchname` 找不到同名 `.url` 条目，都直接报错（64/256 变体缺失记 warn）。
  `--json` 输出里的 `details.entry_icons.<入口ID>.requested_slot` 就是平台真正会去取的那个文件。
- 需要**设计或重设计图标本身**（细线品牌标、画稿定规范、按槽位光学加粗、深浅底双墨色、64/32/16 闸门）时，
  读 [entry-icon-design.md](entry-icon-design.md)。

#### 图标清晰度：两条取图通道与「全槽位高清」方案（2026-11-02 浏览器 + curl 实证）

飞牛取应用图标不是一条路，而是**两条互不相干的通道**：

| 通道 | URL | 用途 | 取的图 |
|---|---|---|---|
| serviceicon | `serviceicon/<app>/ui/images/icon_%7B0%7D.png?size=N` | 桌面 / launchpad / 已安装列表 | `ui/images/` 下的槽位图 |
| 详情弹窗 | `app-center-static/icon/<app>/icon.png` | 应用中心点开卡片的详情弹窗 | FPK 根目录的 `ICON.PNG` |

两个坑叠加会只让「弹窗糊、桌面正常」：

1. **根 `ICON.PNG` 照「ICON=64」惯例只放 64×64** → 弹窗拿小图放大，发糊。
2. **serviceicon 服务端只认 `64/128/256` 三个槽位**，`?size>=512`（或没带 size）一律 fallback 到 `icon_64`，而不是 `icon_0` —— 桌面原图是 512、但 `icon_64` 槽位是小图时照样糊。

**高清方案（无死角）**：把**同一张 ≥512 的母版**原样铺满全部 7 个图标槽位：

```
根 ICON.PNG、根 ICON_256.PNG、
ui/images/icon_0.png / icon_64.png / icon_128.png / icon_256.png / icon_512.png
```

大写命名的项目（Moo 等）入口是 `ui/images/ICON.PNG` / `ICON_256.PNG` / `ICON_64.PNG`
（`ui/config` 的 `icon` 写 `images/ICON.PNG`，没有 `{0}` 占位）——这类项目把这三个槽位同样铺成
**同一张 ≥512 母版**，不要只改 `icon_{0}` 那套命名，否则桌面换新、入口仍旧图。

这样服务端无论走哪条通道、取哪个槽位、传什么 size，拿到的都是同一张大图，由前端自己缩放 → 全场景清晰。走动画图标的（桌面取 `icon_0.gif`、列表/弹窗仍取 png），gif 与 png 两套都要同步高清化。
**不要再按「ICON=64 / ICON_256=256」分别降采样**（官方规格 64/256 是下限不是高清目标；分开降采样会让详情弹窗糊）。

验证：① curl 直测两条通道，serviceicon `size=64/256/512` 与 `icon.png` 都应返回同一张 ≥512；② 浏览器清缓存强刷后，详情弹窗 `icon.png` 的 `naturalWidth` 应从 64 变 512、桌面图标从 256 变 512。

**第三条路：商店索引（清单索引 `moo.json` / `fnpack.json` 的 `icon_url`）**。商店卡片图标走的是清单索引文件里 app 条目的 `icon_url` 字段（指向仓库树内 `<app>/ICON.PNG` 的 raw 直链），与装机后的桌面/弹窗图标是**两套独立文件**。树内惯例 `<app>/ICON.PNG`=64、`<app>/ICON_256.PNG`=256（同样是官方规格下限，不是高清目标）。高清化 = 把**树内这两个文件都换成同一张 ≥512 母版**，`icon_url` 字段本身不用改（路径不变，改的是文件内容）；否则商店卡片图标仍糊。换完推送后商店客户端通常有本地缓存，需让用户「检查更新」/刷新（不自动刷源）。

设备侧批量热改可用一段通用脚本（泛化变量）：把母版 LANCZOS 到 512，铺满 `根 ICON.PNG` + `根 ICON_256.PNG` + `ui/images` 五槽位，并按原文件保留属主/权限；根目录在 `/var/apps/<app>/`，payload 槽位在 `/vol1/@appcenter/<app>/ui/images/`。

发布前至少覆盖首次安装、卸载后安装新版本、启动、停止、重启、卸载保留/删除数据、权限拒绝、依赖不可用、资源不足及所有声明架构。

## CLI 契约

官方 fnpack 当前文档入口（**1.3.4**，2026-12-03 起；1.3.3 自 2026-11-19 起支持签名）：

```bash
fnpack create <appname>
fnpack create <appname> --template docker
fnpack create <appname> --without-ui true
fnpack build
fnpack build --directory <path>
```

1.2.3 二进制实测还接受 `build -d <path>`，但自动化应优先使用帮助中确认的参数，不能把旧 fnOS 设备上的 fnpack 1.0.0 当成发布构建器。

**1.3.3 新增签名（文档只写了「支持在打包时对应用包进行签名」，细节为实测）**：

```bash
fnpack cert status                       # 查看本机开发者证书
fnpack cert import -key ./developer.key -crt ./developer.crt
fnpack build                             # 无证书直接失败
fnpack build --key ./k.pem --cert ./c.pem
fnpack build --nosign                    # 仅本地调试，产物不得分发
```

证书必须由飞牛开发者控制台签发（`Subject O` 为 fnOS）；自签会被拒或不被平台信任。签名覆盖包内全部文件的 SHA-256，**必须在构建最后一步完成**。完整实测、包内 `META-INF/` 结构与平台侧影响见 [package-signing.md](package-signing.md)。

官方 appcenter-cli 文档入口：

```bash
appcenter-cli install-fpk myapp.fpk
appcenter-cli install-fpk myapp.fpk --env config.env
appcenter-cli install-local
appcenter-cli default-volume
appcenter-cli list
appcenter-cli start myapp
appcenter-cli stop myapp
```

不同设备版本的帮助文本可能不完整。远程自动化应先执行只读探测，再调用已验证的子命令，并保留原始输出。

实测补充：

- `--env` 接收的是**环境变量文件路径**（每行 `KEY=VALUE`），不是 `key=value` 字符串。传字符串会得到 `[Error]Something wrong with environment variables.`（内部报 `error while binding environment variable`）。重装时这份 env 必须照抄首次装机那份，否则会静默改掉向导值（内存、磁盘、端口）。
- `install` 与 `install-fpk` **不是一回事**：`appcenter-cli install <appname>` 只按应用名从商店/仓库来源安装，传本地 `.fpk` 路径会失败；本地包必须 `appcenter-cli install-fpk <fpk>`。
- 还可用（设备观测）：`appcenter-cli status <app>`、`appcenter-cli uninstall <app>`、`appcenter-cli install-fpk <fpk> --volume <N> --env <file>`。
- `appcenter-cli` 在设备上位于 `/usr/local/bin/`（PATH 可直接调用），且**必须以 root 运行**：非 root 会 `panic: ApplyPermission … dial unix /run/trim_cgi/rpcbroker: permission denied`。
- `start` 对已在运行的应用报 `error 10500`（平台在 install 后已自动 `APP_STARTED`），属预期，不要重试。
- 安装回调有约 **190 秒**看门狗，超时会把回调斩首并让 `install-fpk` 自身段错误。重活必须走"秒回 + 后台 worker"，见 [vm-app-flow.md](vm-app-flow.md#190-秒安装回调看门狗与秒回模式)。

## 实测的 FPK 容器结构

以下是对 fnpack 1.2.3 基线产物的观察，以及 1.3.3+ 签名增量；不是文档承诺：

- `.fpk` 是 gzip 压缩 tar。
- 外层包含 `manifest`、`app.tgz`、`cmd/`、`config/`、`wizard/` 和图标。
- `manifest.checksum` 等于 `app.tgz` 字节内容的 MD5。
- `cmd/*` 在归档里的可执行位**不是**硬性要求：平台按自己的 mode 安装（实测包内 644 的 `cmd/main` 装机后是 755 且正常运行）。inspect 记 warn，且**多个缺位脚本合并为一行汇总警告**（列出全部文件名），不会按文件刷屏；仍建议在源码树里保持可执行，免得本地脚本与设备行为不一致。
- fnpack 生成的 `app.tgz` 会**重复写入** `config`、`config/privilege`、`config/resource` 等成员（字节完全相同，解包时后者覆盖前者，安装与运行都正常）。`fpk.py inspect` 对**逐字节相同**的重复成员只记 warn；内容不同的重复成员判 error，因为最终落盘的文件会取决于成员顺序。
- **`fnpack build` 每次都会把 `manifest.checksum` 重写成当前 `app.tgz` 的真实 MD5**（实测：源树 manifest 里留着上一个版本的旧值，构建后包内自动变成新值且与 `app.tgz` 的 MD5 相等）。所以改过 `app/` 下的文件不必手工重算校验和；但**平台并不校验它**（checksum 陈旧的包照样装得上），发布前仍应确认包内该项是真值。
- **整包 SHA-256 不可字节复现**：`fnpack` 打 tar 会带条目 mtime，gzip 头带压缩时间戳，连"重打但内容没变"都会得到不同哈希。判断两次构建是否等价要解包 `diff -r` 比载荷文件（或比载荷 MD5），不要拿整包哈希比对。
- fnpack 会把 staging 中的 `.DS_Store` 带入产物，因此构建前必须主动清理或拒绝。同理，`app/bin/` 下的 `__pycache__/`、`*.pyc` 也会被原样打进去（实测让包体多出几十 KB 并污染载荷），跑过测试的目录打包前要清理，测试命令本身带 `PYTHONDONTWRITEBYTECODE=1`。

**签名包（fnpack 1.3.3+）额外成员**：

```text
META-INF/checksums.json   # 逐文件 sha256
META-INF/developer.crt    # 叶证书 PEM
META-INF/signature.json   # RSA-SHA256 + certificate_sha256 + signature
```

签名覆盖 `checksums.json` 列出的全部文件（含 `manifest`、`app.tgz`、图标、`cmd/*`）。因此**任何后处理都会破坏签名**——这也是「先把内容做定、最后一步才 build」这条纪律的来源。详见 [package-signing.md](package-signing.md)。

审计器应验证这些实测不变量，但报错应说明这是当前工具链格式验证，而非永不变化的公开格式。外层发布制品另外生成 SHA-256。
