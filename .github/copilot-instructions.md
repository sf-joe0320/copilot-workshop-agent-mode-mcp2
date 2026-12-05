# 專案協作指示

## 技術限制
- 本專案為純前端專案，只使用 HTML、CSS 與原生 JavaScript。
- 禁止引入任何框架或套件；不要建立 `package.json`，也不要執行 `npm install`。
- 不要引用外部 CDN，所有功能都必須能離線運作。
- 檔案結構固定為根目錄的 `index.html`、`styles.css`、`app.js`。

## 程式風格
- 註解一律使用繁體中文。
- 變數與函式使用英文 camelCase 命名。
- CSS 顏色一律以 `:root` 中定義的 CSS 變數管理，不要在樣式規則中寫死色碼。
- 使用 `const` 與 `let`，不要使用 `var`。
- 建立 DOM 內容時使用 `textContent` 或 `createElement`，不要使用 `innerHTML` 組字串。

## 協作方式
- 修改檔案前，先條列預計修改的檔案與變動內容，等待使用者確認後才開始修改。
- 一次只處理一件事，不要順手進行未被要求的重構。
- 修改完成後，說明如何在瀏覽器中驗證變更。