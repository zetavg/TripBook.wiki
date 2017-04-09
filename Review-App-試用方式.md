此專案有設定 Heroku 的 Review Apps 功能，每次送出 PR 之後，都會自動建立一個相應的測試用網站。但 Review apps 和正式環境仍有一些差異，例如：

- 無法使用 Facebook 登入功能。
- 無法使用第三方社群帳號綁定功能。

在試用時，建議可以先進到控制台 (網址後面加上 `/admin`)，用帳號 `admin@example.com` 和密碼 `admin` 登入後，點選 "Users" 頁籤，就可以從自動建立的假帳號擇一按下 "Sign In" 登入，方便測試功能時在許多使用者之間切換。
