# GitHub star → HTML 清單

把自己的 GitHub star 做成一頁可搜尋的 HTML：依用途分類，每個專案附一句中文用途、最新 release 與收藏日期，也可以標星號、寫註記。

## 需要

- Python 3.9 以上，不用安裝套件
- [GitHub CLI](https://cli.github.com/)，並先執行 `gh auth login`
- 任一 AI 工具，用來分類與寫中文用途

## 步驟

1. 執行 `python stars.py fetch`。它抓取你的 star，並寫出 `to-label.md`。
2. 把 `to-label.md` 的內容交給 AI，將回覆的 JSON 存成同資料夾的 `labels-new.json`。
3. 執行 `python stars.py build`。它把 `labels-new.json` 併入 `labels.json`，刪除 `labels-new.json`，並寫出 `stars.html`。用瀏覽器開啟 `stars.html`。

略過步驟 2 也能產生頁面：專案會放在「未分類」，並顯示 GitHub 原本的說明。

使用 Claude Code 或 Codex 時，在這個資料夾直接說：「照 README 產生我的 star 清單」。

## 分類由誰做

| 工作 | 誰來做 |
|---|---|
| 抓 star、更新 release、產生頁面 | `stars.py` |
| 新專案的分類與中文用途 | AI，只處理還沒分類的專案 |
| 改正分錯的專案、標星號、寫註記 | 你 |

- AI 的分類直接放進清單，不用先逐筆確認。分錯時，修改 `labels.json` 裡該專案的 `category` 或 `use`，再執行 `python stars.py build`。
- 程式不用 GitHub 的 topics 自動分類。topics 由作者自行填寫，有些專案沒有填；內容多半是技術名稱，例如同樣標 `claude-code` 的專案，有用量工具，也有簡報工具。topics 只提供給 AI 當線索。
- 還沒分類的專案會放在「未分類」，並顯示 GitHub 原本的說明。

## 之後新增 star

這個工具不會自動更新。

重做一次步驟 1 到 3，檔名同樣用 `labels-new.json`。`to-label.md` 只會列出還沒分類的專案，已分類的專案保留在 `labels.json`。

## 檔案

| 檔案 | 內容 |
|---|---|
| `stars.py` | 抓資料、產生頁面 |
| `template.html` | 頁面樣式與搜尋功能 |
| `stars.json`、`to-label.md`、`labels.json`、`stars.html` | 執行後產生，內容是你自己的收藏；`.gitignore` 已排除，不會進 git |

## 星號與註記

- 點 ☆ 標星號，在「加註記」輸入文字；輸入後自動存檔。
- 內容存在目前的瀏覽器，重新產生 `stars.html` 後仍然保留。換瀏覽器或換電腦看不到，清除瀏覽資料會一併刪除。

## 注意

- 分類與用途由 AI 撰寫，使用前自行核對。
- 如果你收藏過私人 repo，它的名稱與說明也會出現在產生的檔案裡。把檔案交給 AI 或分享給別人前先檢查。

## 授權

[MIT](LICENSE)
