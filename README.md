# Jerry L. Design 作品集：上架教學

這個資料夾就是完整的網站，沒有後台、不用資料庫，上傳到免費的網頁空間就能上線。

```
jerry-portfolio-site/
├─ index.html        首頁（作品集本體）
├─ form.html         合作需求表單
├─ 404.html          找不到頁面時顯示
├─ img/              所有圖片
├─ og-image.jpg      貼到 LINE / FB / IG 時的預覽圖
├─ favicon.ico 等    網站小圖示
├─ robots.txt        告訴搜尋引擎可以收錄
├─ sitemap.xml       網站地圖（給 Google）
└─ .nojekyll         GitHub Pages 用，不要刪
```

---

## 步驟 1：在 VS Code 預覽

1. 解壓縮後，在 VS Code 選「檔案 → 開啟資料夾」，選 `jerry-portfolio-site`。
2. 左邊「延伸模組」搜尋 **Live Server**（作者 Ritwick Dey）並安裝。
3. 在 `index.html` 上按右鍵 →「Open with Live Server」，瀏覽器就會打開網站。
4. 之後改檔案、存檔，瀏覽器會自動重新整理。

---

## 步驟 2：上線（二選一）

### A. Netlify：最簡單，拖曳就好

1. 到 <https://app.netlify.com/drop>，用 Email 或 GitHub 帳號註冊並登入。
2. 把整個 `jerry-portfolio-site` 資料夾**拖進網頁**。
3. 幾秒後會拿到網址，像 `https://隨機名稱.netlify.app`。
4. 到「Site configuration → Change site name」，把網址改成好記的，例如 `jerryliu-design.netlify.app`。
5. 以後要更新：到該網站的「Deploys」頁，再把資料夾拖進去一次。

### B. GitHub Pages：用 VS Code 管理版本

1. 到 <https://github.com> 註冊帳號（帳號名稱會出現在網址裡，建議取好記的）。
2. 在 VS Code 左邊點「原始檔控制」（分支圖示）→「發佈至 GitHub」。
   - 第一次會要求登入 GitHub。
   - 選 **Public**（公開）。
   - 儲存庫名稱建議用 `你的帳號.github.io`，網址就會是 `https://你的帳號.github.io/`。
3. 到 GitHub 上這個儲存庫 →「Settings → Pages」：
   - Source 選「Deploy from a branch」
   - Branch 選 `main`、資料夾選 `/ (root)`，按 Save。
4. 等 1～3 分鐘，頁面上方會顯示網址。
5. 以後要更新：在 VS Code 改完 →「原始檔控制」輸入說明 → 按「提交」→ 按「同步變更」。

> 之後如果買了自己的網域（例如 `jerryliu.design`），Netlify 和 GitHub Pages 都可以在設定裡綁定。

---

## 步驟 3：網址設定

正式網址 `https://jerry957020.github.io/portfolio2026/` 已經填進 `index.html`、`form.html`、`robots.txt`、`sitemap.xml`。之後如果買了自己的網域，用 VS Code 的「全部取代」（`Ctrl + Shift + H`）把這個網址換成新網址即可。

---

## 步驟 4：讓 Google 找得到

1. 到 **Google Search Console**（<https://search.google.com/search-console>），用 Google 帳號登入。
2. 新增資源 → 選「**網址前置字元**」→ 貼上你的網址。
3. 驗證方式選「**HTML 標記**」，會拿到一行：
   `<meta name="google-site-verification" content="……">`
4. 把這行貼到 `index.html` 的 `<head>` 裡（貼在 `<title>` 下一行就好），存檔後重新上傳，再回 Search Console 按「驗證」。
5. 左邊選「Sitemap」→ 輸入 `sitemap.xml` → 提交。
6. 用「網址審查」貼上首頁網址 →「要求建立索引」。

通常幾天到幾週內，搜尋「劉雋睿」或「Jerry Liu 設計」就會開始出現。

---

## 步驟 5：讓更多地方連到你

Google 會參考「有多少網站連到你」，把網址放到：

- Behance 個人檔案的網站欄
- Instagram 簡介
- LinkedIn
- 104、CakeResume 等求職平台
- 名片、Email 簽名

---

## 上線前檢查

- [ ] **字體**：網站內文用的是「金萱」，只有安裝了這個字的電腦才看得到，其他人會看到備用字體（思源黑體）。要讓所有人都看到金萱，需要購買 justfont 的網頁字型授權，再把它的程式碼加到 `<head>`。
- [ ] **個人資料**：頁尾目前有手機和 LINE，網站被收錄後，任何人都查得到。如果不想公開，可以在 `index.html` 搜尋 `0922` 和 `jerry611278`，刪掉那兩行。
- [ ] **作品介紹**：8 件平面作品的介紹目前是暫時性文字，之後換成正式內容。
- [ ] 用手機打開網址檢查一次。
- [ ] 把網址貼到 LINE 給自己，看預覽圖有沒有出現。

---

## 之後想改內容

- 文字和作品資料都在 `index.html` 裡，用 VS Code 的搜尋（`Ctrl + F`）找要改的字。
- 換圖片：把新圖放進 `img/`，用一樣的檔名覆蓋，或改 `index.html` 裡的路徑。
- 改完記得更新 `sitemap.xml` 裡的 `lastmod` 日期，再重新上傳。
