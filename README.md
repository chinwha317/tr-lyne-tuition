# Tr. Lyne 英文課程｜學費明細管理系統

## 部署到 GitHub Pages
1. 建立 GitHub repository。
2. 將 `index.html` 上傳至 repository 根目錄。
3. 進入 Settings → Pages。
4. 在 Build and deployment 選擇 Deploy from a branch，Branch 選 `main`、資料夾選 `/ (root)`，儲存。
5. 等待 GitHub Pages 發布完成，即可使用網站網址。

## 使用方式
- 第一次使用：至「收費設定」下載 Excel 範本，依照欄位填寫學生、上課紀錄與鐘點費，再匯入。
- 日常使用：在「學生管理」維護學生資料，在「上課紀錄」登記每堂課。
- 「學費明細」選擇學生及月份，即自動計算時數、堂數與應繳金額。
- 定期至「收費設定」匯出 Excel 備份。

## 資料保存與限制
此版本使用瀏覽器 localStorage 保存資料。資料只存在目前使用的瀏覽器／裝置，不會自動同步到其他裝置，也不會寫回 GitHub 上的 Excel。請定期匯出備份。
匯入 Excel 會取代目前資料。Excel 必須包含 `Students`、`Lessons`、`Settings` 三個工作表及範本欄位。
本網站使用 SheetJS CDN 讀寫 Excel，使用時需要網路連線以載入該程式庫。

## Excel 工作表
- `Students`: student_id, 姓名_中文, 姓名_英文, 性別, 就讀學校, 年班級
- `Lessons`: lesson_id, student_id, 上課日期(YYYY-MM-DD), 上課時數
- `Settings`: 設定項目, 數值；其中 hourly_rate 是每小時鐘點費
