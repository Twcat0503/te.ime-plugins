# 檔案地圖

| 路徑 | 用途 |
| --- | --- |
| `README.md` | 目錄網址、信任等級、收錄流程、本機檢查 |
| `AGENTS.md` | 專案規則（人與 AI agent 共用） |
| `CLAUDE.md` | 引用 `AGENTS.md` |
| `SITEMAP.md` | 本檔 |
| `CHANGELOG.md` | 目錄的變更：收錄、更新、移除外掛 |
| `LICENSE` | Apache-2.0 授權全文 |
| `catalog.ini` | 外掛目錄，`te-plugin` 與設定視窗讀取；由 `scripts/catalog.py build` 產生 |
| `plugins/README.md` | 描述檔的欄位與範例 |
| `plugins/<id>.ini` | 每個外掛的描述檔 |
| `scripts/catalog.py` | `build` 產生 `catalog.ini`；`check` 檢查描述檔、目錄並下載檢查每個 `.zip` |
| `.github/workflows/check.yml` | push、PR 與每週執行 `catalog.py check`（含 `te-plugin validate-catalog`） |
| `.gitattributes` | 統一 LF |
| `.gitignore` | 排除 `*.local.md` 與本機的 te.ime 原始碼 |
