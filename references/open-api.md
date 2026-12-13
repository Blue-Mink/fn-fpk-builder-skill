# 开放 API（api-scope / JS SDK / 后端 trimapp）

来源：`developer.fnnas.com` 开放 API 文档（`/api/overview/`、`/api/calling/`、`/api/platform-config/`、`/api/authorization/*`、`/api/error-codes/`），快照 2026-12-13。系统要求：`1.2.0401+`（App 1.34.0+）。

## 1. 门槛：`config/resource` 声明 `api-scope`

```json
{ "api-scope": ["trim.file.userAccess", "trim.file.userAcl"] }
```

官方文档列出的 5 个**常用**取值（原文措辞为「常用」，不是穷举）：

| scope | 能力 |
|---|---|
| `trim.file.sharedAccess` | 应用共享授权（管理员为应用固定目录授权；查询/删除） |
| `trim.file.userAccess` | 用户个人授权（当前用户选目录/文件；查询/删除） |
| `trim.file.userAcl` | `trim.file.checkUserACL` 文件权限检查 |
| `trim.file.path` | `trim.file.convertPath` 路径转换 |
| `trim.system.getPlatformConfig` | 读取系统语言/版本 |

要点：
- **声明 scope 只是前提**，实际可访问范围仍由「用户授权 + 管理员设置 + token 校验」决定；只声明实际需要的 scope。
- scope 决定应用启动时是否拿到 `TRIM_API_TOKEN`。
- `trim.app.center` 属应用中心授权模型，**不在上述开放 API 文档清单内**，但平台实现接受（本组织 Moo 应用实际声明并在真机运行）；本文不把它写成开放 API 契约。
- `TRIM_API_TOKEN` 在官方文档中只定义用于 `POST /api/v1/trimapp`；`/app-center/v1/*` 是面板/daemon 通道（面板登录态、`appcenter-cli`、Unix Socket），不要混用。

## 2. 前端：JS SDK

```bash
npm install @trimjs/web-app
```

```js
import { TrimApp } from '@trimjs/web-app'
const app = new TrimApp()
app.isWeb            // 宿主内嵌页面
app.isStandaloneWeb  // 独立浏览器打开
```

- **`manifest` 必须 `micro_app=true`**，否则页面不会按微应用环境加载，SDK 能力初始化失败。
- 独立浏览器环境下，需要用户参与的文件/授权能力走 `openAppAuth(method, params, { target, features })` + `redirectUri` 回调（业务 `state` 原样带回）。
- 页面能力（**无宿主限制**，均返回 `Promise<void|null>`）：`openFile(path)` / `showFileDetails(string[])` / `openFileManager(path)` / `openAppSetting()` / `openURL(url, target?, features?)` / `setTitle(str)` / `setExitPageTips({title?, content?})`（**无参调用 = 清除**）/ `close()`；这些**不需要 scope**。
- 事件订阅（**仅 Web 宿主**）：`$on('os/theme'|'os/language', cb)`；文档要求 `sdk.isWeb === true && sdk.isStandaloneWeb === false`。移动端内嵌页与独立浏览器页**不支持**（不报错、静默失效），不要在这些环境暴露依赖它的入口。
- `getPlatformConfig(): Promise<PlatformConfig>` → `{ theme:'dark'|'light', language, systemLanguage?, appVersion?, systemVersion, format:{date?, time?} }`（页面初始化首选；后端同名 req 只回 `systemLanguage/systemVersion`）。
- 授权选择器（**平台内直调**，`isStandaloneWeb === false`）：
  - 共享授权（**仅管理员、仅目录**）：`pickSharedFile({ title, okText, sidebarGroup, creatable, disabledPaths })` / `authorizeSharedFile(path)`；普通用户调用返回 `{code:1, msg:'仅管理员可进行此操作'}`，授权路由回调返回 `{status:'error', error:'access_denied'}`。
  - 用户个人授权：`pickUserFile({ directory, accept, multiple, sidebarGroup, title, okText })` / `authorizeUserFile(path)`；`directory:true` = 选目录（**单选**，传 `multiple` 也按单目录），`directory:false` = 选文件（`accept` 限扩展名，文件授权**直接返回结果、不进授权列表**）。
  - `sidebarGroup` 枚举六值：`myFiles`（我的文件）/ `otherShare`（他人共享）/ `external`（外接存储）/ `remote`（远程挂载）/ `favorites`（我的收藏）/ `team`（团队）；不传按默认顺序。
  - 独立浏览器：`const state = createAuthState(); await sdk.openAppAuth('pickSharedFile'|'pickUserFile', params, { target:'_blank', features:'width=750,height=630' })`，`params` 带 `appName`/`redirectUri`/`state`；回调页用 `sdk.parseAppAuthCallback(window.location.href)` 解析并**校验 `state`**。

## 3. 后端：统一 `POST /api/v1/trimapp`

```http
POST /api/v1/trimapp
Unix Socket: /var/run/trim_open_gateway_apiscope.socket
Content-Type: application/json
Authorization: Bearer <TRIM_API_TOKEN>
```

```json
{ "reqId": "1", "req": "trim.system.getPlatformConfig", "appName": "your-app", "data": {} }
```

响应：`{ "reqId", "code", "msg", "data" }`，`code=0` 为成功。

后端能力清单：

| req | scope | 说明 |
|---|---|---|
| `trim.system.getPlatformConfig` | `trim.system.getPlatformConfig` | 返回 `{systemLanguage, systemVersion}`，`data` 固定 `{}` |
| `trim.file.getSharedAccessibleFolders` / `trim.file.delSharedAccessibleFolder` | `trim.file.sharedAccess` | 应用共享授权的查询/删除（**req 名必须带 `trim.file.` 前缀**，表内简写不可照抄） |
| `trim.file.getUserAccessibleFolders` / `trim.file.delUserAccessibleFolder` | `trim.file.userAccess` | 用户个人授权的查询/删除（**必须带 `data.uid`**） |
| `trim.file.checkUserACL` | `trim.file.userAcl` | 返回 `readable/writable/deletable`；路径不存在时三者全 `false` |
| `trim.file.convertPath` | `trim.file.path` | 内部路径 → 展示路径，`language` 必填 |

`data` 入参与响应形状（照抄错一处就得 `400 200001` / `404 200005`）：

- 个人授权查询/删除必带 `data.uid`；**共享授权不需要 uid**。
- 查询回 `{paths:[...]}`（共享/个人同）；删除回 `{suc:true}`，入参 `{uid?, path}`。
- `checkUserACL` 入参 `{uid, path}`（`path` 可为 string[]），响应是**数组** `[{path, readable, writable, deletable}]`；路径不存在时三者全 `false`。
- `convertPath` 入参 `{path, language}`（`path` 可为数组），响应 `{status:0, result:[{path, semanticPath}]}`。
- `getPlatformConfig` 后端只回 `{systemLanguage, systemVersion}`，`data` 固定 `{}`。

授权模型差异（选型关键）：
- **共享授权**：管理员操作、**只能选目录**、对整个应用生效（多用户共享同一目录）。
- **用户个人授权**：按 uid 隔离、目录单选；文件授权直接返回结果、**不进授权列表**。

## 4. 错误码

JS SDK：`0` 成功；`1000000` 服务/内部异常；`1000001` 登录/认证失败；`1000002` 管理员权限或 scope 不足；`1000030` 请求不合法或路径不支持；`1000300` 未找到已安装应用；`1000701` 路径不存在；`1003103` 应用权限校验失败；`1003201` 管理员已关闭普通用户授权能力。

后端 API：`200/400 + 200001 Invalid Params`；`401 + 200004 Unauthorized`（无有效 token）；`403 + 200003 Forbidden`（scope 未声明或 token 无该 scope）；`404 + 200005 Not Found`（`req` 写错/版本不支持）；`200/500 + 200006 Internal Error`。

排障顺序：后端先看 HTTP 状态码 → `code` → `msg`；403 优先查 scope，404 优先查 `req` 拼写与系统版本。

## 5. 打包侧检查清单

- [ ] `config/resource` 的 `api-scope` 与代码里真正调用的 `req` 一一对应，无多余 scope
- [ ] 用到 JS SDK ⇒ `manifest` 加 `micro_app=true`
- [ ] 后端只用 `TRIM_API_TOKEN` 调 `/api/v1/trimapp`，不落盘、不进前端、不打日志
- [ ] `TRIM_API_TOKEN` 视为可轮换凭据：启动时读取，不缓存到配置文件
- [ ] 独立浏览器场景实现 `redirectUri` 回调与 `state` 校验
