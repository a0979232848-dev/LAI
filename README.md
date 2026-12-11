# 同學家網站：上線與後台使用說明

這個資料夾就是完整的網站。網站分成兩部分：

- **版面**：`index.html`、`img/`（照片與 Logo）
- **可以在後台修改的內容**：`content/` 資料夾
  - `news.json` 最新消息
  - `environment.json` 教室環境照片
  - `testimonials.json` 家長回饋
  - `faq.json` 家長常見問題
  - `settings.json` 聯絡資料（電話、地址、時間、接送、立案字號、FB／IG）
- `.pages.yml` 是後台的設定檔，**不要刪除**。

後台使用免費的 **Pages CMS**（https://pagescms.org），網站放在免費的 **GitHub Pages**。

---

## 第一次上線（只要做一次，約 20 分鐘）

### 1. 註冊 GitHub 帳號
到 https://github.com 註冊免費帳號。建議用同學家的公務 Email。

### 2. 建立網站倉庫並上傳檔案
1. 登入後點右上角「+」→「New repository」。
2. Repository name 填 `tongxuejia`（或任何英文名稱），選 **Public**，按「Create repository」。
3. 在新頁面點「uploading an existing file」。
4. 把解壓縮後**資料夾裡的所有檔案和資料夾**拖進去（包含 `content`、`img`、`index.html`、`.pages.yml`、`README.md`）。
   - 注意：`.pages.yml` 是隱藏檔，Mac 請在 Finder 按 `Command + Shift + .` 顯示隱藏檔再拖曳。
5. 按「Commit changes」。

### 3. 開啟網站
1. 在倉庫頁面點「Settings」→ 左側「Pages」。
2. Source 選「Deploy from a branch」，Branch 選 `main`、資料夾 `/ (root)`，按「Save」。
3. 等 1～3 分鐘，頁面上方會出現網址，例如 `https://你的帳號.github.io/tongxuejia/`。這就是網站。

### 4. 開啟後台
1. 到 https://app.pagescms.org ，點「Sign in with GitHub」並授權。
2. 選擇剛剛的 `tongxuejia` 倉庫。
3. 左側會出現：最新消息、教室環境照片、家長回饋、家長常見問題、聯絡資料與基本資訊。

### 5.（建議）綁定自己的網域
1. 向網域商（如 Gandi、GoDaddy、PChome 買網址）購買網域，例如 `tongxuejia.com.tw`。
2. 在 GitHub「Settings → Pages → Custom domain」填入網域，並依畫面說明到網域商設定 DNS。
3. 勾選「Enforce HTTPS」。

### 6. 讓 Google 找得到
1. 到 https://search.google.com/search-console 加入網站，送出網址。
2. 到 https://business.google.com 建立「Google 商家」，地址、電話與網站一致。

---

## 日常使用後台

| 想做的事 | 在後台這樣做 |
|---|---|
| 公告消息 | 最新消息 → 新增一筆 → 填標題、日期、內容，可加照片 → Save |
| 讓某則消息排在最前面 | 打開該則 → 打開「置頂」 |
| 放教室照片 | 教室環境照片 → 新增 → 上傳照片、寫說明 → Save |
| 放家長回饋 | 家長回饋 → 新增 → 內容與署名（請先取得家長同意） |
| 改常見問題 | 家長常見問題 → 直接修改、新增或刪除 |
| 改電話、地址、時間 | 聯絡資料與基本資訊 → 修改 → Save |

按 Save 之後約 1～3 分鐘，網站就會自動更新。

**照片建議**：上傳前把照片縮小到寬度 1600 像素以內、檔案 500KB 以內，網頁會載入得比較快。手機可用內建的「調整大小」或 LINE 傳給自己的「一般畫質」。

**區塊沒有內容時**：「教室環境」和「家長回饋」沒有資料時，會顯示「整理中」；新增第一筆後就會自動換成照片與內容。

---

## 需要改版面或文字時

理念、四堂課、六年藍圖、營隊、英語等介紹文字寫在 `index.html` 裡，不在後台。需要修改時，可以在 GitHub 直接編輯 `index.html`，或請協助架站的人處理。
