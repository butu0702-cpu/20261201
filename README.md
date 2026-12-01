# 文創設計學系｜系所網站

以台灣土地與日常文化為靈感打造的響應式系所形象網站，包含系所介紹、學習路徑、招生聯絡資訊，以及可依年份、類別和關鍵字搜尋的歷屆榮譽牆。

## 本機預覽

這是零建置步驟的靜態網站，直接以瀏覽器開啟 `index.html` 即可。也可從專案資料夾啟動簡易伺服器：

```sh
python -m http.server 8000
```

接著瀏覽 `http://localhost:8000`。

## 榮譽牆資料

榮譽牆目前附有 8 件**示範資料**。正式公開前請以系上確認過的得獎資訊取代 `app.js` 的 `works` 陣列內容，並確認學生姓名與作品圖片已取得刊登同意。卡片視覺使用 CSS 插畫，不依賴外部圖片。

## Render 部署

專案已提供 `render.yaml` Blueprint。將此專案推送到 GitHub 後，在 Render 建立 **Blueprint** 並選擇該 GitHub repository，Render 會依 `render.yaml` 建立靜態網站服務。更新預設服務名稱可在 `render.yaml` 的 `name` 欄調整。
