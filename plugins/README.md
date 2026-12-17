# 外掛描述檔

每個外掛一個檔案 `<id>.ini`。檔名就是外掛的 id（小寫英文字母、數字、`-`、`_`，開頭是字母或數字，最多 64 個字元），必須和 `.zip` 裡的資料夾名稱與 `plugin.ini` 的 `id` 相同。格式是 UTF-8 的 `名稱 = 值`，`#` 或 `;` 開頭的行是註解。

| 欄位 | 必填 | 內容 |
| --- | --- | --- |
| `name` | 是 | 顯示名稱 |
| `version` | 是 | 版本，和 `.zip` 裡 `plugin.ini` 的 `version` 相同；設定視窗依 SemVer 判斷可不可以更新 |
| `kind` | 是 | `data`（資料包）或 `program`（獨立程式） |
| `trust` | 是 | `official` 或 `verified`（見[根目錄的說明](../README.md#信任等級)） |
| `license` | 是 | SPDX 授權代號，限允許清單，和 `.zip` 裡 `plugin.ini` 的 `license` 相同 |
| `author` | 否 | 作者 |
| `homepage` | 否 | 首頁，`https://` 網址 |
| `description` | 否 | 一句話說明 |
| `min_te_version` | 否 | 需要的最低 te.ime 版本，例如 `0.1.0` |
| `url.<平台>` | 至少一個 | `.zip` 的 `https://` 下載網址 |
| `sha256.<平台>` | 和 `url.<平台>` 成對 | `.zip` 的 SHA-256，64 個十六進位字元 |
| `size.<平台>` | 否 | `.zip` 的位元組數 |

`<平台>` 是 `any`、`windows-x64`、`windows-arm64`、`linux-x64`、`linux-arm64`、`macos-arm64`、`macos-x64`。資料包通常只有一份 `any`；程式外掛每個平台各一份，不能用 `any`。

SHA-256 從發佈端的 `SHA256SUMS` 或 GitHub release asset 的 digest 取得，CI 會實際下載比對。

## 範例

資料包：

```ini
name = 範例詞表
version = 1.0.0
kind = data
trust = official
license = Apache-2.0
author = The te.ime Authors
homepage = https://github.com/Twcat0503/te.ime
description = 示範資料包的格式
url.any = https://github.com/<owner>/<repo>/releases/download/<tag>/te-plugin-example-pack-1.0.0.zip
sha256.any = <64 個十六進位字元>
size.any = <位元組數>
```

程式外掛列出每個平台：

```ini
name = 跨裝置同步
version = <版本>
kind = program
trust = official
license = Apache-2.0
url.windows-x64 = https://github.com/<owner>/<repo>/releases/download/<tag>/te-plugin-sync-<版本>-windows-x64.zip
sha256.windows-x64 = <64 個十六進位字元>
url.linux-x64 = …
sha256.linux-x64 = …
url.macos-arm64 = …
sha256.macos-arm64 = …
```

改完描述檔，執行 `uv run scripts/catalog.py build` 更新 `catalog.ini`，再執行 `uv run scripts/catalog.py check`。
