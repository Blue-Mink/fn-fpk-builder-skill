# FPK 包签名（fnpack 1.3.3+，现行 pin 1.3.4）

## 结论先行

- 官方已有整页《应用签名》（`docs/quick-started/app-signing.md`）：OpenSSL 生成私钥/CSR → 开发者中心签发 → `fnpack cert import|status` → `fnpack build`，并明确签名包内含 `META-INF/signature.json`、`checksums.json`、`developer.crt`，上传与安装时都会校验。
- 文档**未写明**的是：`checksums.json` / `signature.json` 的 JSON 字段格式、证书本地约束（RSA≥2048、`digitalSignature`、`codeSigning` EKU、非 CA）以及平台拒绝时的具体错误行为；这些来自 1.3.3 实测。
- **1.3.4（2026-12-03）**官方更新日志只写「同步更新各平台下载链接和安装示例」，未声明签名行为变化；本技能已把 pin 升到 1.3.4（各平台哈希见 `references/provenance.json`），签名流程仍按 1.3.3 实测执行。
- 从 `fnpack 1.3.3` 起，**`fnpack build` 默认要求开发者证书**；没有证书直接失败，只有 `--nosign` 能出未签名包，且工具自己会警告「仅供本地调试，不要分发或发布」。
- 签名是**构建期产物**：签名覆盖包内每个文件的 sha256。打包后再改任何文件（回写 manifest、内嵌前端、重打 app.tgz）＝签名立即失效。**签名必须是最后一步**。

## 命令（1.3.3 实测）

```bash
# 查看/导入开发者证书（证书由飞牛开发者控制台签发）
fnpack cert status
fnpack cert import -key ./developer.key -crt ./developer.crt   # 首次
fnpack cert import -crt ./developer.crt                        # 续期/换证

# 签名打包（默认使用已导入证书）
fnpack build
fnpack build --key ./developer.key --cert ./developer.crt

# 未签名打包：仅限本地调试
fnpack build --nosign
```

实测行为：

| 场景 | 结果 |
|---|---|
| 无证书、无 `--nosign` | `Packing failed. Developer certificate is not configured.`（rc≠0，不出包） |
| 无证书 + `--nosign` | 出包，警告 `Building an unsigned package for local debugging. Do not distribute or publish this package.` |
| `--nosign` 同时给 `--key/--cert` | `Packing failed. --nosign cannot be used with --key or --cert` |
| 导入自签证书（Subject `O` 不是 fnOS） | 拒绝：`Certificate platform mismatch. fnpack requires a fnOS certificate` |
| 导入自签证书（Subject `O=fnOS`） | **通过**（客户端只查 Subject O；真正的链校验在平台侧） |

证书内容约束（报错原文）：必须是 RSA ≥2048、`digitalSignature` 用途、`codeSigning` EKU、**不能是 CA 证书**。

## 签名包结构（实测，1.3.3）

未签名包与签名包的 tar 成员差异只有 `META-INF/`：

```text
META-INF/checksums.json   # {"version":1,"hash":"sha256","files":[{"path","sha256"}...]}
META-INF/developer.crt    # 叶证书 PEM（随包分发）
META-INF/signature.json   # {"version":1,"algorithm":"RSA-SHA256","certificate_sha256","signature"}
```

- fpk 本体是 gzip 流，解压后为 tar；`app.tgz` 是第一个成员。
- `checksums.json` 覆盖 `ICON.PNG`、`ICON_256.PNG`、`app.tgz`、`cmd/*`、`config/*`、`manifest` 等全部文件。
- 签名包比同内容未签名包大约 2.7 KB。
- 校验方式（离线自检）：解包 → 逐文件重算 sha256 对比 `checksums.json` → 用 `developer.crt` 验 `signature.json`（`openssl dgst -sha256 -verify`）。

## 平台侧现状与影响

| 版本 | 行为 |
|---|---|
| ≤ 1.2.1102 | **完全无 FPK 签名校验**（`trim_app_center` 的 `trimpkg` 无 sign/verify 符号；`appcenter.app_package` 只存 md5 `checksum`） |
| 1.2.1202 | 更新说明：「手动安装应用将检查 fpk 签名，校验通过的…」（原文截断）。**未签名包是被拒绝、还是仅提示，尚未证实** |

受影响面（务必按此排查）：**所有走 appcenter 安装引擎的本地包**——界面手动安装、`appcenter-cli install-fpk`、以及第三方商店（Moo 等）通过 `/rpc/v1/install/task`（`package_type=path`）的安装与升级。`update/task` 是否同样校验**未知**。

## 实操规则

1. **先证书、后发布**：向飞牛开发者控制台申请 `developer.key` / `developer.crt`，用 `fnpack cert import` 落到构建机；私钥只进 CI secret，不入库、不进日志。
2. **顺序**：准备全部内容（前端产物、manifest 终稿、图标）→ `fnpack build`（签名）→ 只做只读校验，不再改包。
3. **`--nosign` 只用于本地调试**：产物不得上传 Release、不得进商店索引。
4. **同源即可信**：签名证明「构建者身份」，不证明内容安全；商店侧仍要做自己的 sha256/minisign 校验（Moo 走 minisign，与 FPK 签名互不替代）。
5. **本技能所有 build 都强制未签名**：`scripts/fpk.py` 固定 `fnpack 1.3.4`，并在内部命令追加 `--nosign`，不导入也不读取证书；`--fnpack` 只替换二进制、不会开启签名。需要签名的发布构建必须在技能之外直接用原生 `fnpack cert import` + `fnpack build`。

## 待证实（升级 1.2.1202 后按序验证）

1. `appcenter-cli install-fpk` 装未签名包 → 记录报错码/文案；
2. 同一未签名包经第三方商店（`install/task`, `package_type=path`）安装 → 是否同判；
3. 已签名包在 1.2.1102 与 1.2.1202 双版本安装 → 确认向后兼容；
4. `update/task`（升级）与自更新路径是否同样要求签名。
