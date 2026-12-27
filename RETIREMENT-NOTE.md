# 退役備註（2026-12-27）

- 本倉庫對應舊網站 `family-financial-management-system.pages.dev`（Cloudflare Pages `family-system`）。
- 相關 Firebase 專案 `2026-10-12-family`（`family-3d0a5`）及 `family-fin`（`family-fin-a6dd1`）由 Ken 於 2026-12-27 指示備份後刪除；`ya-sandbox` 暫緩保留，與本倉庫無關。
- 刪除前備份：兩個 RTDB 及 Auth 用戶清單已匯出至 AG-01 本機私人備份並以 SHA-256 清單核對；私人家庭數據不入 GitHub。
- Cloudflare 設定：Git `tlee20860-dotcom/old-AI-WA-FAMILY`、branch `main`、build `exit 0`、Production 環境變數名稱 `DB_TARGET`（值不入倉庫）、無 bindings／自訂網域；最後 Production commit `7a5433e`，部署總數 739。
- 後繼系統：93 家庭入帳 V3 `ai-wa-fs.pages.dev`（倉庫 `AI-WA-FS`，Supabase）。
- 本倉庫保留作歷史原始碼；舊 Firebase／Cloudflare 服務退役後不可再依賴。
