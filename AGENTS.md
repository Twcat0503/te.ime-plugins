# te.ime-plugins 專案規則

本檔是這個 repo 規則的單一真相來源（人與 AI agent 共用）；`CLAUDE.md` 只引用本檔。設計依據是 te.ime 的 [ADR-0043](https://github.com/Twcat0503/te.ime/blob/main/docs/adr/0043-plugin-distribution-and-management.md)。

## 專案概要

- te.ime 的官方外掛目錄：`plugins/<id>.ini` 描述檔產生 `catalog.ini`。`te-plugin` 與三平台設定視窗從 `main` 分支的 raw 網址讀 `catalog.ini`，所以 **push 到 `main` 就等於對所有使用者發佈**。
- 外掛的 `.zip` 不進 git；描述檔裡的網址指向外掛作者的 GitHub Release。
- 每個檔案的用途見 [SITEMAP.md](SITEMAP.md)。

## 指令

```sh
uv run scripts/catalog.py build     # 從 plugins/*.ini 重新產生 catalog.ini
uv run scripts/catalog.py check     # 描述檔、catalog.ini、下載並檢查每個 .zip
```

兩者都需要 te.ime 的原始碼（`--te-ime <資料夾>`，預設依序找 `TE_IME_DIR`、`./te.ime`、`../te.ime`）。

## 規則

- `catalog.ini` 只由 `scripts/catalog.py build` 產生，不手改；改描述檔的同一個 commit 一起更新。
- 目錄格式、授權允許清單與壓縮檔規則以 te.ime 的 `scripts/build-catalog.py`、`scripts/package-plugins.py` 與 `te-plugin` 為準。`scripts/catalog.py` 只呼叫它們並下載檢查，不複製規則；規則要改就改 te.ime。
- 只登錄由 CI 建置、公開發佈的 `.zip`。本機建出的檔案含本機路徑與帳號名稱，不可上傳或登錄。
- `sha256` 從發佈端的 `SHA256SUMS` 或 release asset 的 digest 取得，再由 `check` 實際下載比對。
- 程式外掛只收能從公開原始碼由 CI 建出的版本；`trust = official` 只給 te.ime 維護者發佈的外掛。
- `scripts/catalog.py` 只用 Python 標準函式庫（≥ 3.11）。
- 註解只寫「為什麼」；檔案用途記在 SITEMAP，變更記在 CHANGELOG。

## 紀錄

- 新增、更新、移除外掛與使用者看得到的變更：`CHANGELOG.md`。
- 新增、移動、刪除檔案：`SITEMAP.md`。
- 做決定的人在紀錄裡寫「維護者」。

## Git

- Commit message 用英文 Conventional Commits：`feat:`（收錄外掛）、`fix:`、`docs:`、`chore:`、`ci:`。
- 只有在被要求時才 commit、push 或開 PR。
- `reset --hard`、`push --force`、刪分支、改寫歷史、刪除非本次建立的檔案，一律先詢問。
- repo 是公開的：不寫入帳號、email、token、本機絕對路徑；機器專屬的內容寫在 `AGENTS.local.md`（`.gitignore` 已排除 `*.local.md`）。
