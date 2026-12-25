# te.ime 外掛目錄

[te.ime](https://github.com/Twcat0503/te.ime) 的官方外掛目錄。te.ime 設定視窗「外掛」分頁的「外掛目錄…」（beta.7 叫「瀏覽官方與已驗證外掛…」）與 `te-plugin catalog` 讀的就是這裡的 [`catalog.ini`](catalog.ini)：

```text
https://raw.githubusercontent.com/Twcat0503/te.ime-plugins/main/catalog.ini
```

目前收錄：

| id | 名稱 | 版本 | 種類 | 平台 |
| --- | --- | --- | --- | --- |
| `sync` | 跨裝置同步（`te-sync`） | 0.1.0-beta.13 | 程式 | windows-x64、linux-x64、macos-arm64 |
| `dev-terms` | 開發者縮寫 | 1.0.0 | 資料包 | 全部 |
| `example-pack` | 資料包範例 | 1.0.0 | 資料包 | 全部 |

`sync` 來自 te.ime 的 [v0.1.0-beta.13](https://github.com/Twcat0503/te.ime/releases/tag/v0.1.0-beta.13) release，`dev-terms` 來自 [v0.1.0-beta.10](https://github.com/Twcat0503/te.ime/releases/tag/v0.1.0-beta.10)，`example-pack` 來自 [v0.1.0-beta.7](https://github.com/Twcat0503/te.ime/releases/tag/v0.1.0-beta.7)。`dev-terms` 需要 te.ime 0.1.0-beta.10 以上才有作用：舊版可以安裝，但會略過含數字的詞。從設定視窗的目錄安裝需要 te.ime 0.1.0-beta.7 以上（舊版沒有 `te-plugin`）。

## 這個 repo 放什麼

- 每個外掛一個描述檔 `plugins/<id>.ini`：名稱、版本、種類、授權、信任等級，以及每個平台的下載網址與 SHA-256（格式見 [plugins/README.md](plugins/README.md)）。
- `catalog.ini` 由 `scripts/catalog.py build` 從描述檔產生，不手改。
- 外掛本身（`.zip`）不放在 git 裡，放在外掛作者的 GitHub Release，由 CI 建置。te.ime 自己的外掛來自 te.ime 的 release。

`sync` 用自架 hub 同步時，架設步驟與連不上的處理見 te.ime 的[架設同步用的 hub](https://github.com/Twcat0503/te.ime/blob/main/docs/sync-hub.md)。

設計依據是 te.ime 的 [ADR-0043](https://github.com/Twcat0503/te.ime/blob/main/docs/adr/0043-plugin-distribution-and-management.md)。

## 信任等級

| 等級 | 意思 |
| --- | --- |
| `official` | te.ime 維護者發佈的外掛 |
| `verified` | 第三方作者的外掛，經維護者審查後收錄 |

只有從上面的官方網址讀到的目錄才會顯示這兩種等級；其他目錄網址的外掛一律當成第三方來源，安裝前會顯示警語。

## 收錄外掛

開 PR 新增或修改 `plugins/<id>.ini`，同一個 PR 執行 `scripts/catalog.py build` 更新 `catalog.ini`。CI 會檢查：

- 描述檔的格式與必填欄位，授權在允許清單裡（Apache-2.0、MIT、BSD-2-Clause、BSD-3-Clause、ISC、CC0-1.0、CC-BY-4.0、MPL-2.0、Unlicense）。
- `catalog.ini` 和描述檔一致，而且 `te-plugin` 讀得懂。
- 下載每個 `.zip`，比對大小與 SHA-256；壓縮檔裡沒有危險的路徑或符號連結，只有一個 `<id>/` 資料夾，裡面 `plugin.ini` 的 id、種類、版本與授權和描述檔相同。
- 資料包只含 `plugin.ini`、宣告的詞庫檔與授權／說明檔，不夾帶程式；詞庫檔的每一行格式正確（英文詞可以含數字，例如 `GPT4`）。
- 程式外掛的執行檔：Windows 版是 `.exe`，Linux 與 macOS 版有執行權限。

程式外掛（`kind = program`）裝好後會在使用者的電腦上執行，只收能從公開原始碼由 CI 建出的版本。CI 每週會再下載一次所有外掛，確認發佈的檔案沒有被換掉或刪除。

## 在本機檢查

需要 Python 3.11 以上（或 [uv](https://docs.astral.sh/uv/)）與 te.ime 的原始碼：驗證規則來自 te.ime 的 `scripts/build-catalog.py` 與 `scripts/package-plugins.py`。

```sh
git clone https://github.com/Twcat0503/te.ime ../te.ime
uv run scripts/catalog.py build
uv run scripts/catalog.py check
```

- `--te-ime <資料夾>`：te.ime 原始碼的位置，放在子命令前面（預設依序找 `TE_IME_DIR`、`./te.ime`、`../te.ime`）。
- `check --te-plugin <執行檔>`：另外用 `te-plugin validate-catalog` 讀一次目錄。
- `check --offline`：不下載外掛。

## 授權

這個 repo 的檔案以 [Apache-2.0](LICENSE) 授權。各外掛的授權寫在它的描述檔與 `.zip` 裡。
