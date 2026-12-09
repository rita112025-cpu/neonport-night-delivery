# 霓虹港外送夜騎

一款原創的 3D 網頁開放城市遊戲，叫「霓虹港外送夜騎」。

玩家在虛構城市「霓虹港」的夜晚街道騎機車送外賣：到夜市攤位取餐，在時限內送到客人門口，同時要遵守紅綠燈、避開車流和測速照相。

**線上遊玩：** https://rita112025-cpu.github.io/neonport-night-delivery/

## 玩法

- 一班 4 分鐘。
- 取餐和交貨都要減速到 30 km/h 以下。
- 越早送達，小費越多；全程沒有擦撞或闖紅燈，另外加好評獎金。
- 限速 50 km/h，經過測速點超速會被罰款。
- 紅燈時駛入路口會被罰款；時速表旁會顯示前方號誌。
- 擦撞車輛要賠錢。
- 收工時顯示結算：完成單數、罰單、闖紅燈、擦撞、淨收入和最佳紀錄。

罰款、賠償與報酬都只是遊戲數值，不代表真實法規金額。

## 操作

| 按鍵 | 功能 |
|---|---|
| W / ↑ | 催油門 |
| S / ↓ / 空白鍵 | 煞車；停住後再按是倒車 |
| A / D / ← / → | 轉向 |
| P / Esc | 暫停 |
| H | 按喇叭 |
| M | 音效開關 |

手機和平板在觸控裝置上會顯示畫面按鈕。

## 執行方式

整個遊戲只有 `index.html` 一個檔案，不需要安裝或建置。

- 線上遊玩：開啟 https://rita112025-cpu.github.io/neonport-night-delivery/ （由 GitHub Pages 從 `main` 分支發佈）
- 直接用瀏覽器開啟 `index.html`，或
- 用任何靜態網頁伺服器提供這個資料夾，例如：

```bash
python3 -m http.server 8000
```

然後開啟 `http://localhost:8000`。

需要網路連線，用來載入：

- three.js r128（從 cdnjs.cloudflare.com 載入）
- Noto Sans TC 字型（從 Google Fonts 載入；載入失敗時改用系統字型）

## 技術

- 3D 繪圖：three.js r128
- 音效：Web Audio API 即時合成，沒有外部音檔
- 最佳紀錄與音效開關存在瀏覽器的 localStorage

## 目前限制

- 車輛只會直行，到城市邊界後從另一端出現，不會轉彎。
- 沒有多人連線，也沒有故事劇情。
- 只在無頭 Chromium（軟體繪圖）測試過，尚未在實體手機、實體 GPU 或 Safari 上驗證。

## 授權

本專案以 [MIT License](LICENSE) 授權。

執行時從 CDN 載入的第三方資源不包含在本 repo 內，依各自的授權條款使用：

- three.js：MIT License
- Noto Sans TC（Google Fonts）：SIL Open Font License 1.1
