# 個人作品集 | Steven Yin's Portfolio

本 Repository 收錄我於「AI 輔助全端程式設計與專案實作班」期間的網頁開發作品，涵蓋響應式網頁設計、前端互動、資料處理、CRUD、RESTful API 串接及會員身分驗證等實作。

目前以網頁工程師及資訊系統開發為職涯發展方向，持續透過專案累積開發與除錯經驗。

- [網頁展示首頁（GitHub Pages）](https://yinsteven.github.io/my-portfolio/)
- [GitHub 個人頁面](https://github.com/yinsteven)

## 一、代表作品 | Featured Projects

### 01. Vue.js 會員登入與待辦事項管理系統

結合 Vue.js 前端框架與 Flask 會員 API，實作會員身分驗證、登入狀態管理及待辦事項操作介面。

**使用技術：** Vue 3、Bootstrap 5、JavaScript、Axios、Flask API、Cookie、LocalStorage、SweetAlert2

**主要功能：**

- 會員登入、登出及 Auth-Token 驗證
- 透過 Cookie 與 LocalStorage 保存登入憑證，並於頁面載入時驗證登入狀態
- 依登入狀態切換畫面及會員資訊
- 待辦事項新增、編輯、刪除及完成狀態切換
- 待辦事項狀態篩選及未完成數量統計

[程式碼](./20261210-Vuejs-todos%28%E7%99%BB%E5%85%A5%29.html) ｜ [前端頁面](https://yinsteven.github.io/my-portfolio/20261210-Vuejs-todos%28%E7%99%BB%E5%85%A5%29.html)

> 本作品的會員功能需搭配 Flask 後端 API（目前前端設定為 `http://127.0.0.1:8080`）。待辦事項目前使用 Vue 前端陣列管理，未串接資料庫持久化儲存。

### 02. ERP 產品管理系統

以模擬企業產品管理情境為主題，建立中古歐洲酒館風格的產品管理後台，練習前後端分離及 RESTful API 資料交換。

**使用技術：** HTML5、CSS3、Bootstrap 5、JavaScript、jQuery、AJAX、Python Flask、SweetAlert2

**主要功能：**

- 產品資料新增、查詢、更新及刪除（CRUD）
- AJAX 串接 Flask RESTful API
- 產品資料列表渲染與分頁
- Bootstrap Modal 操作介面及操作結果提示

[程式碼](./CRUD%E4%B8%B2%E6%8E%A5API%28Flask%29.html) ｜ [前端頁面](https://yinsteven.github.io/my-portfolio/CRUD%E4%B8%B2%E6%8E%A5API%28Flask%29.html)

> 完整 CRUD 操作需啟動對應的 Flask 後端服務；GitHub Pages 僅提供前端展示。

### 03. 職能治療介紹 SPA

結合過往職能治療專業背景與網頁開發技術，製作職能治療主題的單頁式響應式介紹網站。

**使用技術：** HTML5、CSS3、Bootstrap 5、JavaScript、jQuery、WOW.js、Animate.css

**主要功能與特色：**

- 單頁式網站導覽與多區塊內容設計
- RWD 響應式網頁排版
- 職能治療相關資訊與服務內容呈現
- 滾動動畫與網頁互動效果

[程式碼](./%E8%81%B7%E8%83%BD%E6%B2%BB%E7%99%82SPA%E5%B0%88%E6%A1%88.html) ｜ [線上展示](https://yinsteven.github.io/my-portfolio/%E8%81%B7%E8%83%BD%E6%B2%BB%E7%99%82SPA%E5%B0%88%E6%A1%88.html)

## 二、其他網頁作品 | Other Projects

| 作品名稱 | 實作重點 | 程式碼 |
| --- | --- | --- |
| 地方美食 Open Data 網頁 | 開放資料應用與美食資訊呈現 | [查看](./0929%20travalfood.html) |
| 個人介紹 SPA | 單頁式版面、個人資訊呈現、會員表單介面與視覺設計 | [查看](./20261027%20SPA.html) |
| 課程線上報名表單 | 表單排版、JavaScript 欄位驗證、單選與複選操作 | [查看](./%E8%AA%B2%E7%A8%8B%E5%A0%B1%E5%90%8D%E8%A1%A8%E5%96%AE.html) |
| 個人履歷網頁 | 個人經歷與履歷資訊排版 | [查看](./%E5%B1%A5%E6%AD%B7.html) |
| 湖人隊主題網頁 | HTML、CSS 網頁排版與主題視覺呈現 | [查看](./%E6%B9%96%E4%BA%BA%E9%9A%8A%E9%A0%81%E9%9D%A2.html) |

其他課堂練習收錄於 [上課練習](./%E4%B8%8A%E8%AA%B2%E7%B7%B4%E7%BF%92/) 資料夾。

## 三、使用技術 | Tech Stack

| 類別 | 技術 |
| --- | --- |
| 前端開發 | HTML5、CSS3、JavaScript |
| UI 與響應式設計 | Bootstrap 5、RWD、Font Awesome |
| 前端互動與框架 | jQuery、Vue.js 3、SweetAlert2 |
| API 串接 | AJAX、Axios、JSON、RESTful API |
| 後端串接 | Python、Flask |
| 身分驗證與瀏覽器儲存 | Auth-Token、Cookie、LocalStorage |
| 開發與版本控制 | VS Code、Git、GitHub、GitHub Pages |

## 四、執行方式 | Getting Started

1. 下載或複製本 Repository：

   ```bash
   git clone https://github.com/yinsteven/my-portfolio.git
   cd my-portfolio
   ```

2. 使用 VS Code 開啟專案，透過 Live Server 執行各 HTML 頁面。
3. 若要操作 ERP 或會員登入功能，請另行準備並啟動相容的 Flask API，確認前端 API 位址及跨來源請求（CORS）設定正確。

**注意：** GitHub Pages 為靜態網站託管服務，本 Repository 主要收錄前端頁面，不包含完整 Flask 後端執行環境。部分 API 功能無法直接在線上展示頁操作。

## 五、關於我 | About Me

我是尹相睿（Steven Yin），過去擁有約七年醫療產業工作經驗，曾擔任兒童職能治療組組長，累積需求分析、問題解決、溝通協調與團隊合作經驗。

目前朝全端網頁開發與資訊系統開發領域發展，期望結合過往職場經驗與資訊技術，持續提升系統開發及實務應用能力。

---

---

## 三個月學習歷程與心得

在這三個月的全端程式設計課程中，我從零開始接觸程式設計，逐步建立網頁開發的基礎觀念，並透過課堂練習及專案實作，了解前端、後端及資料庫之間的運作關係。

### 1. HTML、CSS、JavaScript 基礎語法

- 了解 HTML 網頁結構、標籤及表單元件的應用。
- 學習 CSS 樣式設定、版面配置及響應式網頁設計（RWD）。
- 熟悉 JavaScript 變數、陣列、物件、條件判斷、迴圈及函式等基礎語法。
- 學習 DOM 操作、事件監聽、表單驗證及動態資料渲染。
- 運用 Bootstrap 與 jQuery 提升網頁開發效率。

### 2. Flask 後端 API 開發

- 了解後端伺服器的基本運作方式。
- 學習 RESTful API 設計及 GET、POST、PUT、PATCH、DELETE 等 HTTP 請求方法。
- 實作資料新增、查詢、修改及刪除（CRUD）。
- 學習 SQLite 資料庫操作及 SQL 基礎語法。
- 了解會員註冊、登入、密碼雜湊及 Auth-Token 身分驗證機制。
- 使用 Postman 進行 API 功能測試與除錯。

### 3. Vue.js 前端框架

- 了解 Vue.js 資料驅動及響應式更新的開發觀念。
- 學習雙向資料綁定、條件渲染、列表渲染及事件綁定。
- 運用 Methods、Computed 等功能處理資料及操作邏輯。
- 學習前端狀態管理、資料篩選及動態畫面更新。
- 透過點餐系統、待辦事項及會員登入系統等專案累積實作經驗。

### 4. 基本網頁架構與系統開發觀念

- 了解前端、後端、資料庫各自的功能與職責。
- 建立單頁式網站（SPA）及響應式網頁的設計觀念。
- 了解 Client-Server 架構、HTTP 請求與回應流程。
- 學習資料格式、檔案配置、程式碼結構及功能模組化觀念。
- 了解 Cookie、LocalStorage 等瀏覽器資料儲存機制。
- 學習 Git 版本控制、GitHub 專案管理及 GitHub Pages 網頁部署。
- 培養透過瀏覽器開發者工具進行問題分析及除錯的能力。

### 5. 前後端串接與系統整合

- 運用 AJAX、Axios 進行前後端資料傳輸。
- 了解 JSON 資料格式及 API 資料交換流程。
- 將前端使用者操作、後端商業邏輯及資料庫操作相互整合。
- 學習 API 回傳狀態碼、錯誤訊息及例外處理。
- 了解 CORS 跨來源資源共享及身分驗證機制。
- 透過 ERP 產品管理系統及會員登入系統，建立完整的前後端資料流與開發觀念。

---

## 學習心得

從最初完全沒有程式設計基礎，到目前能夠理解網頁架構、API 運作及前後端串接流程，這三個月最大的收穫，不僅是學習不同的程式語法與開發工具，更是逐步建立系統化的邏輯思考、需求分析及問題解決能力。

目前仍有許多技術需要持續精進，但已具備基礎的全端網頁開發觀念，能夠理解各項功能背後的運作邏輯，並透過查閱資料、除錯及 AI 輔助開發等方式解決問題。未來期望透過更多實際專案與職場經驗，將所學轉化為獨立開發及系統維護的能力。
