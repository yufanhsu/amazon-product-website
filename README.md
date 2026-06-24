# PickNest — Amazon 聯盟行銷網站

為新世代打造的極簡 Amazon 聯盟（Associates）選品網站。暖奶油莫蘭迪配色、響應式設計、純 HTML/CSS/JS，免框架、免後端，可直接部署到任何靜態主機。

## 檔案結構

```
picknest/
├── index.html        首頁（Hero、分類、熱銷精選、品牌特色）
├── products.html     精選商品（分類篩選 + 商品卡片）
├── blog.html         購物指南（文章列表）
├── about.html        關於我們
├── disclosure.html   聯盟揭露聲明（Amazon 必要）
├── privacy.html      隱私權政策（Amazon 必要）
├── css/style.css     全站樣式
└── js/main.js        互動（選單、篩選、捲動動畫）
```

## 上線前你一定要做的事

### 1. 換上你自己的 Amazon Associate Tag（最重要）
所有商品按鈕目前使用佔位連結：
```
https://www.amazon.com/?tag=YOUR_ASSOCIATE_TAG
```
請把 `YOUR_ASSOCIATE_TAG` 全部替換成你核准後拿到的追蹤 ID（例如 `picknest-20`），
並把網址換成真正的商品連結（建議用 Amazon Associates 後台的 SiteStripe 產生）。
快速尋找：在 `index.html` 與 `products.html` 搜尋 `YOUR_ASSOCIATE_TAG`。

> ⚠️ 未經核准前請勿放上真實聯盟連結並對外導流，需遵守 Amazon Associates 營運協議。

### 2. 商品圖片
目前商品以 emoji 佔位（避免版權問題）。核准後，建議改用 Amazon 提供的官方產品圖
（透過 SiteStripe 或 Product Advertising API 取得），勿任意盜用他站圖片。

### 3. 替換聯絡信箱與品牌資訊
全站的 `hello@picknest.example` 換成你的真實信箱；如需改品牌名，搜尋 `PickNest` 一併替換。

## 如何讓 Amazon 審核通過（重點提醒）
- 網站需有**實質內容**：本站已含首頁、商品、部落格、關於、揭露、隱私六頁。建議再把
  `blog.html` 的文章寫成真正的完整內容，增加原創性。
- **聯盟揭露聲明**與「As an Amazon Associate I earn from qualifying purchases.」已內建於
  `disclosure.html` 與頁尾，請保留。
- 確保網站可公開存取（已部署到網域），再回到 Associates 申請表填入網址。

## 部署方式（擇一，皆免費）
- **GitHub Pages**：上傳整個資料夾到 repo，Settings → Pages 選 main 分支即可。
- **Netlify / Vercel / Cloudflare Pages**：拖曳資料夾或連結 repo，自動部署。
- **一般虛擬主機**：用 FTP 把所有檔案上傳到網站根目錄。

本機預覽：在資料夾內執行 `python3 -m http.server` 後開啟 http://localhost:8000

## 自訂配色
打開 `css/style.css` 最上方的 `:root`，調整 `--cream`、`--clay`、`--sage` 等變數即可換色。
```
