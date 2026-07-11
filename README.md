# 密碼外洩查詢與強度檢測 Password Checker

[![Live](https://img.shields.io/badge/demo-online-brightgreen)](https://password.sectools.tw)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

免費線上密碼安全工具，由 [SecTools.tw](https://sectools.tw) 維護。

👉 **線上使用：[password.sectools.tw](https://password.sectools.tw)**

## 功能

- **密碼外洩查詢** — 比對密碼是否曾出現在資料外洩中，資料來自 [Have I Been Pwned](https://haveibeenpwned.com/)。
- **密碼強度檢測** — 使用 [zxcvbn](https://github.com/dropbox/zxcvbn) 估算強度、破解所需時間並給中文改善建議。
- **強密碼產生器** — 以瀏覽器安全亂數（`crypto.getRandomValues`）產生高強度密碼，可調長度與字元集。
- **Email 外洩查詢** — 查詢 Email 是否出現在已知外洩事件，資料來自 [XposedOrNot](https://xposedornot.com/)。

## 隱私設計

**密碼絕不外送。**

- 強度分析（zxcvbn）與密碼產生完全在瀏覽器端執行。
- 外洩查詢採 **k-anonymity**：在本機計算密碼的 SHA-1 雜湊，只把雜湊的**前 5 碼**送到 Have I Been Pwned 的 range API，比對回傳清單後在本機判斷是否命中。伺服器無從得知你查的完整密碼。
- Email 查詢會將輸入的 Email 傳送至 XposedOrNot API（此為查詢所必需）。

本站為純靜態頁面（單一 `index.html`），不含後端、不記錄任何輸入。

## 技術

- 純前端，無建置流程；`crypto.subtle` 需在 HTTPS 或 localhost 下執行。
- 資料來源 API：
  - Pwned Passwords range：`https://api.pwnedpasswords.com/range/{prefix}`
  - XposedOrNot：`https://api.xposedornot.com/v1/breach-analytics?email=`

## 本地開發

```bash
git clone https://github.com/stwater20/password-checker.git
cd password-checker
python3 -m http.server 8000   # 開 http://localhost:8000
```

## License

[MIT](LICENSE)。密碼外洩資料由 Have I Been Pwned 提供，Email 外洩資料由 XposedOrNot 提供，資料著作權與使用條款依各服務規範。
