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

## 三個月學習歷程與心得

在這三個月的全端程式設計課程中，我從零開始接觸程式設計，逐步建立網頁開發的基礎觀念，並透過課堂練習及專案實作，了解前端、後端及資料庫之間的運作關係。

### 1. HTML、CSS、JavaScript 基礎語法

- 學習 HTML 網頁結構、標籤及表單元件。
- 學習 CSS 樣式設定、版面配置及 RWD 響應式設計。
- 熟悉 JavaScript 基礎語法及邏輯運算。
- 學習 DOM 操作、事件監聽及表單驗證。
- 運用 Bootstrap 與 jQuery 提升開發效率。

### 2. Flask 後端 API 開發

（接續貼上內容）

### 3. Vue.js 前端框架

（接續貼上內容）

### 4. 基本網頁架構與系統開發觀念

（接續貼上內容）

### 5. 前後端串接與系統整合

（接續貼上內容）

### 學習心得

（接續貼上心得）
