# Cold Call 排隊器（公開版）

俾 cold call 團隊用嘅網頁工具：每個人用自己 Google 帳戶登入，揀自己份 Google Sheets 名單，逐個排隊打電話，㩒結果自動打下一個，結果寫返 Sheets。

## 點用
1. 開網站，㩒「試吓 Demo」可以先用假資料試流程，唔會真打。
2. 真用嗰陣用自己 Google 帳戶登入，揀自己份 Sheets（要有電話同稱呼欄）。
3. iPhone 用家：先去「設定 → Apps → 預設 Apps → 通話」揀 SIMPlus 做預設通話 app，㩒打出去就會用 SIMPlus 號碼。
4. 收線返嚟㩒結果（上客／未能接通／沒興趣／再跟進／資料錯／西客），成行會 highlight 對應顏色寫返 Sheets，停頓 3 秒自動打下一個。有人聽㩒「有人聽」直接入六個掣版面，唔使拉上拉落；開場白可以手動熄咗，上客後可以暫停同上司溝通再 resume。

## 私隱
- 名單只存喺使用者自己部電話嘅瀏覽器（localStorage），唔上傳去任何伺服器。
- Google 登入係使用者自己授權，網站直接向 Google 拉佢自己份 Sheets。
- 唔好將客戶名單貼入任何 AI 對話；用完可以一㩒清除全部資料。

## 部署（管理員）
1. GitHub repo：`cold-call-queue`（Public），將 `index.html` 放喺 repo 根目錄。
2. Settings → Pages → Deploy from branch（main / root），等公開 link 出嚟。
3. Google Cloud Console：開 project，啟用 Google Sheets API 同 Google Picker API，建立 OAuth 網頁 Client ID，將 GitHub Pages 網址加入「授權 JavaScript 來源」。
4. 將 Client ID／API Key／App ID 填入網站設定（或寫入 index.html 預設值再重新上載），其他人開 link 就直接登入自己 Google 用。
5. 上線後驗證一次：真 Google 登入、揀 Sheets、拉名單、打一通測試、結果寫返 Sheets。

## 狀態（2026-12-14）
- Demo、貼名單／CSV 匯入、去重、報告、設定流程已測試。
- 真 Google 登入／Picker／寫返 Sheets 未驗證，要等 GitHub Pages 網址同 Client ID 設定完成先試到。
