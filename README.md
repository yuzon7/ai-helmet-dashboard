# AI 無人機高樓巡檢與 BIM 整合系統（AI 戰情室 — GitHub Pages 版）

本資料夾為 100% 還原原版 Streamlit 戰情室（`rerun/dashboard.py`）畫面、數據與即時事件紀錄邏輯的靜態網頁版本，已針對 GitHub 檔案大小限制（< 50 MB）將影片壓縮最佳化為 1080p H.264 `+faststart`，可直接發布至 **GitHub Pages**。

## 檔案內容

- `index.html`：完整戰情室網頁（內建 71 秒 `ai_inspection_log.csv` 巡檢數據與完整事件判斷邏輯）
- `uav_AI_web.mp4`：70 秒 1080p H.264 AI 辨識巡檢影片（< 40 MB，支援瀏覽器串流拖拉）
- `.nojekyll`：停用 Jekyll 編譯，確保靜態檔案原封不動發布

## 發布至 GitHub Pages 步驟

```powershell
cd c:\Users\LUN\Desktop\YoLo\deploy_github_pages

git init -b main
git add .
git commit -m "Deploy AI UAV Safety Command Center"

# 連結到您的 GitHub 儲存庫並推送
git remote add origin https://github.com/<您的帳號>/<儲存庫名稱>.git
git push -u origin main
```

推送完成後，前往 GitHub 儲存庫頁面：
**Settings → Pages → Build and deployment → Source 選擇 `Deploy from a branch` → Branch 選擇 `main` / `/ (root)` → Save**。

等待約 1 分鐘後即可透過以下網址開啟戰情室：
`https://<您的帳號>.github.io/<儲存庫名稱>/`
