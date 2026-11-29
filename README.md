# 餐飲 App 高擬真研究原型 v1.0.0

**非官方、僅供介面研究與新功能測試。** 無帳號登入、無正式會員、無實際訂單或付款，不產生可核銷 QR Code，不收集個人資料。請僅使用虛構測試地址。

## 1. 在 Windows 本機執行
1. 解壓縮全部檔案，保留 `assets`、`.github` 資料夾。
2. 安裝 Python 3（已安裝 Anaconda/Miniconda 也可使用其終端機）。
3. 雙擊 `START.bat`；或在 VS Code 開啟解壓縮資料夾，在終端機執行 `python -m http.server 8000`。
4. 瀏覽器開啟 `http://localhost:8000`。若批次檔開啟瀏覽器早於伺服器就緒，重新整理即可。不要直接雙擊 index.html（ES module 需要 HTTP）。

## 2. 部署至 GitHub Pages
- 建立新的 GitHub repository，分支為 `main`。將解壓縮後的**資料夾內所有檔案**提交至 repository 根目錄（含 `.github/workflows/pages.yml`、`.nojekyll`）。
- 使用 GitHub Desktop 或 VS Code/Git 提交可保留隱藏檔。若用 GitHub 網頁上傳，請確認 `.github/workflows/pages.yml` 也存在。
- Repository → Settings → Pages → Build and deployment → Source 選 **GitHub Actions**。
- Actions → Deploy demo to GitHub Pages → Run workflow（或再次推送 main 分支觸發）。部署完成後 Settings → Pages 會顯示實際網址。
- GitHub Pages 是否可用於私人 repository 取決於 GitHub 方案。請確認你有權公開錄影中的商標與廣告圖片；若無，先在本機使用，或替換為自製素材後再公開部署。原型不能當作官方 App 對外提供服務。
- 手機瀏覽器開啟部署網址，Android Chrome 可由選單「安裝應用程式／新增至主畫面」，iOS Safari 可由分享選單「加入主畫面」。是否顯示安裝提示依瀏覽器而異。

## 3. 操作測試
| 測試 | 操作 |
|---|---|
| 首頁 | 滑動活動卡片，點選後開啟活動詳情及功能入口 |
| 點數 | 更多 → 開發者測試模式 → 增加 3000 點 |
| 兌換 | 回饋優惠 → 回饋商品 → 確認兌換 → 查看我的回饋券 → 使用回饋券 → 模擬完成核銷 |
| 優惠 | 回饋優惠 → 選優惠分類 → 優惠卡片 → 使用優惠 → 模擬完成核銷 |
| 手機點餐 | 手機點餐 → 選測試餐廳 → 商品 → 數量/客製化 → 購物車 → 模擬結帳 |
| 外送 | 歡樂送2.0 → 立即或預約 → 增加測試地址 → 繼續 → 點餐 → 模擬結帳 |
| 訂單狀態 | 更多 → 開發者測試模式 → 訂單狀態下拉選單 |
| 重置 | 更多 → 開發者測試模式 → 重置全部資料 |
| 資料備份 | 開發者測試模式 → 匯出/匯入 JSON（僅匯入本程式匯出的可信資料） |

## 4. 如何新增功能
此版本刻意使用 HTML、CSS、原生 JavaScript ES modules，不需要 npm 安裝或打包。`npm run check` 僅用於有 Node.js 的開發者檢查語法。

- `index.html`：App 殼、對話框、導覽容器。
- `style.css`：手機版面、廣告、會員卡、列表、按鈕及各類互動樣式。
- `data.js`：首頁活動 `campaigns`、點數商品 `rewards`、優惠券 `coupons`、菜單 `menu`、虛構餐廳 `stores`。可直接調整價格、點數、分類、圖片及供應狀態。
- `app.js`：`fresh()` 初始資料、`render()` 畫面切換、`act()` 操作事件、`save()` 本機保存。新增功能可在 `render` 中加入新頁面函式，並在 `act` 中新增按鈕操作。`data-act` 與 `data-id` 是按鈕與行為的橋接。
- `assets/`：由錄影擷取的廣告和商品圖片及自製 DEMO 圖示。未保存錄影內真實會員碼、會員編號或完整畫面截圖。
- `manifest.webmanifest`、`sw.js`：PWA 設定與離線快取。更新版建議修改 `sw.js` 的 CACHE 版本，並更新 FILES 新增素材。
- `.github/workflows/pages.yml`：GitHub Pages 部署。

## 5. 來源與重現範圍
主要依據：使用者提供的 2026-11-29 手機 App 錄影 `1000031682.mp4`（約 35 秒），擷取不含會員資料的廣告及餐點圖片，還原首頁、回饋、優惠、回饋券列表、外送設定與更多頁面。
公開資料參考：
- https://campaign.mcdonalds.com.tw/fbpost/?v=201402181 （活動資訊）
- https://campaign.mcdonalds.com.tw/TNC/ （點數及回饋條款）
- https://campaign.mcdonalds.com.tw/FAQ/ （常見問題、歡樂送）

未展示的頁面與操作，包括點餐、客製化、結帳、訂單紀錄、甜心卡及問卷等，皆是為測試所設計的近似流程，並非經驗證的官方畫面。優惠期限沿用錄影所示日期，刻意不隨現實日期到期，以便重播操作；不可用時段依錄影示意。商品價格、餐廳、地址、付款及配送為假資料。點數模擬即時入帳，與正式服務可能延後派發不同。所有外部官方連結只會在手動點選參考資料時開啟。商標及原始廣告素材權利歸原權利人所有。

## 6. 驗證與限制
- 通過 Node.js 語法檢查。
- 以 Chromium 行動版 390×844 測試主要互動：首頁、導覽、點數設定、兌換、回饋券核銷、優惠券核銷、取餐、預約外送、訂單建立，及儲存資料序列化，均通過，無 JavaScript 例外。
- 測試環境阻止 localhost 瀏覽器導航，故上述瀏覽器測試採內嵌同一份 CSS/JS、圖檔 data URL 及模擬 localStorage 的方式執行。實際 GitHub 部署、PWA 安裝與離線快取、真正瀏覽器跨重新整理的持久化、手機原生行為尚未實機驗證。
- 沒有帳號登入、真實交易、可核銷代碼、GPS 或官方 API。不是完整原版 App 的原始碼，也不是逐像素完全復刻。
