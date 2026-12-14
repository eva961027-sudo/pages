# 草日 SODAY｜品牌購物網站

> 讓傳統，成為生活的一部分。

草日 SODAY 是一個以苗栗苑裡藺草編織工藝為核心的文創生活品牌網站。網站以日系簡約、自然材質與留白為視覺方向，介紹品牌故事與工藝，同時提供商品瀏覽、購物車、課程體驗與預約意願填寫等互動功能。

## 網站連結

- **正式網站（Render）**：[https://soday-yuanli-mlly.onrender.com/#home](https://soday-yuanli-mlly.onrender.com/#home)
- **GitHub 專案**：[https://github.com/eva961027-sudo/pages](https://github.com/eva961027-sudo/pages)

## 專案內容

網站提供下列頁面與功能：

- **首頁**：品牌主視覺、品牌簡介、主打商品、系列介紹、工藝特色與課程體驗入口。
- **商品商城**：日常穿搭、居家生活與特色禮品分類；支援排序、商品詳細介紹與加入購物車。
- **購物車**：可增加或減少數量、移除商品，並以瀏覽器 `localStorage` 暫存購物車內容。
- **品牌故事與工藝介紹**：介紹苑裡藺草文化、材料與編織工序，以及品牌與在地工藝師合作的理念。
- **客製服務**：展示色彩、尺寸、禮盒與團體訂製服務，並提供需求表單。
- **課程體驗**：介紹藺草 DIY 課程與苑裡店內導覽，可填寫希望日期、時段、人數與聯絡方式。
- **聯絡我們**：聯絡表單、常見問題、配送與售後保養資訊。
- **響應式版面**：支援桌機與手機瀏覽。

## 技術與資料說明

本專案是單頁式靜態網站，使用原生 HTML、CSS 與 JavaScript 製作，沒有使用前端框架，也不需要建置或安裝套件。

商品價格、課程資訊與日期時段目前為展示／預約意願用途。購物車不會建立正式訂單，也沒有串接金流、庫存或資料庫。客製、聯絡與課程表單只會在頁面顯示示意訊息，不會實際寄送或保留名額。

目前商品圖、部分工藝圖與字型以外部網址載入，因此瀏覽網站時需要網路連線；若外部圖片來源改變，對應圖片也可能無法顯示。

## 檔案與資料夾結構

```text
pages/
├── index.html   # 網站全部內容：頁面結構、CSS 樣式與 JavaScript 互動
└── README.md    # 專案說明、本機啟動與部署方式
```

目前沒有 `src/`、`public/` 或 `assets/` 資料夾；網站樣式與功能集中在 `index.html`，圖片則由外部網址載入。

## 在自己的電腦上啟動

### 方法一：直接開啟

1. 下載或複製專案到電腦。
2. 在檔案總管中找到 `index.html`。
3. 以瀏覽器開啟該檔案，即可瀏覽網站。

### 方法二：使用本機網站伺服器

若電腦已安裝 Python 3，請在專案資料夾開啟終端機並執行：

```bash
py -m http.server 8000
```

接著在瀏覽器開啟 [http://localhost:8000](http://localhost:8000)。如你的環境使用 `python` 指令，可改用：

```bash
python -m http.server 8000
```

使用完畢後，在終端機按 `Ctrl + C` 停止伺服器。

## Render 部署方式

網站已部署為 Render **Static Site**，使用 GitHub 儲存庫 `eva961027-sudo/pages` 的 `main` 分支：

- **Root Directory**：留空（使用儲存庫根目錄）
- **Build Command**：留空（本網站不需要建置）
- **Publish Directory**：`.`（發布根目錄中的 `index.html`）
- **正式網址**：[https://soday-yuanli-mlly.onrender.com/#home](https://soday-yuanli-mlly.onrender.com/#home)

### 重新部署或更新網站

Render 已連接 GitHub 儲存庫。更新 `main` 分支中的網站檔案並推送後，Render 會自動建立新的部署。若自動部署未開始，也可在 Render 專案的 **Manual Deploy** 選擇最新 commit 手動部署。

如要在 Render 建立新的 Static Site，從 Render Dashboard 選擇 **New → Static Site**，連接 GitHub 並選取 `eva961027-sudo/pages`，再使用上述分支與目錄設定即可。

## 後續可擴充項目

- 將表單連接電子郵件服務或後端 API，正式接收課程與客製需求。
- 串接訂單、庫存、物流與付款服務，啟用完整電商流程。
- 將外部圖片整理到專案的 `assets/` 資料夾，統一管理品牌素材。
- 補上正式店址、課程實際場次、名額與取消規範。