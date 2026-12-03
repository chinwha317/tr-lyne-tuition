# Tr. Lyne Google Sheets 雲端版－PIN 自助設定更新版

本次更新依照確認事項：
- 老師使用一次性啟用碼自行建立 PIN，之後可在「收費設定」自行修改 PIN。
- PIN 以每次隨機 salt + SHA-256 雜湊保存；不把 PIN 明文寫入程式或 Google Sheets。
- Excel 匯出內容及欄位維持原樣，不更動資料表結構。
- Google Sheets 與 Apps Script 仍由系統管理者的 Google 帳號持有及執行。管理者/檔案擁有者仍有能力存取試算表內容，這個架構不能保證對管理者保密。
- GitHub 主畫面圖示檔案已由使用者另行上傳，本更新不需再覆蓋圖示。

## 更新前重要事項
1. 先確認目前正式版可用，並從「收費設定」下載一份 Excel 備份。
2. 不要重新執行 `initializeSystem()`，除非你確定要建立/初始化資料庫；本次更新不需要重建資料庫。
3. 本次只需更新 Apps Script 的 `Code.gs` 和 `Index.html`，不需更改 `appsscript.json`、Google Sheets 工作表或 GitHub 圖示檔。

## 更新步驟
1. 在 Apps Script 編輯器中，將本套件 `Code.gs` 全文覆蓋原本 `Code.gs`。
2. 將本套件 `Index.html` 全文覆蓋原本 HTML 檔案 `Index` 的內容。
3. 儲存專案。
4. 在 Apps Script 函式下拉選單選擇 `issueTeacherActivationCode_`，按「執行」。這個函式只在首次改用自助 PIN 或老師忘記 PIN 需要重設時執行。
5. 到「執行紀錄」查看 Logger 輸出的 16 碼一次性啟用碼，透過私密管道交給老師。不要放在 GitHub、公開訊息或程式碼裡。啟用碼只能成功使用一次。
6. 部署 → 管理部署作業 → 編輯目前 Web App → 版本選「新版本」→ 部署。沿用原本執行身分「我」及「所有人」存取設定。
7. 老師重新整理 GitHub Pages 網址，輸入一次性啟用碼並自行建立 6～32 位英數字 PIN。建立成功後啟用碼立即失效。
8. 老師日後可在「收費設定 → 修改登入 PIN」自行修改。修改後，其他裝置上的既有登入工作階段會失效，需要重新登入。

## 老師忘記 PIN 時
管理者需在 Apps Script 編輯器再次執行 `issueTeacherActivationCode_`，將新產生的一次性啟用碼私下交給老師。此操作會使舊 PIN 失效，老師必須用新啟用碼重新建立 PIN。

## 安全性說明
- 本版不保存 PIN 明文，並加入以瀏覽器識別碼為基礎的嘗試次數限制（最多 5 次，鎖定約 15 分鐘）。此限制屬基本防護，並非企業級身分驗證，不能抵禦所有繞過方式。
- Apps Script Web App 仍以管理者身分存取管理者 Drive 中的 Google Sheets。管理者作為擁有者仍可讀取資料；老師自行設定 PIN 只保護系統登入，不會讓資料對管理者加密或不可見。
- 若未來要做到管理者也無法讀取資料，必須改用老師自己的 Google 帳號持有資料庫/後端，或採用端到端加密等不同架構。

## 保留項目
Students、Lessons、Settings 工作表結構不變；Excel 匯出檔名、工作表內容與欄位不變。
