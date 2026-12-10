# Anti運作區 — AntiGravity 專案規則書

本檔案定義 `Anti運作區`（GitHub 公開倉庫：`anti-workspace`）的開發、同步、部署與資安標準流程，供 AI Agent 與本機作業一致遵守。

## 1. 專案基本定位
- **專案名稱**：Anti運作區（`anti-workspace`）
- **倉庫性質**：GitHub **公開倉庫（Public）**
- **部署平台**：**GitHub Pages**（來源：`main` 分支根目錄 `/`）
- **線上網址**：`https://coolman1024cool-man.github.io/anti-workspace/`
- **用途**：AntiGravity 個人運作與專案整合入口區（公開網頁、工具入口與跨電腦標準作業區）

## 2. 跨電腦協作 SOP（避免雲端衝突）
1. **純本機磁碟存放**：本專案僅放置於純本機磁碟（例如 `D:\Anti運作區`），**嚴禁放進 Google Drive / OneDrive 等雲端硬碟同步資料夾**，避免 `.git` 損毀。
2. **換新電腦第一次使用**：直接執行 `git clone https://github.com/coolman1024cool-man/anti-workspace.git`，**不要**重複初始化建立第二個倉庫。
3. **開工必做**：開始作業前先確認遠端狀態（`git fetch` / `git status`），若有遠端更新先執行 `git pull` 再修改。
4. **收工必做**：完成資安檢查後，僅 stage 本次相關檔案並完成 `commit + push` 同步至 GitHub。

## 3. 開工與收工流程
### 開工
1. 讀取本檔 `ANTIGRAVITY.md` 與對應之 Obsidian 專案筆記（`Anti運作區.md`）。
2. 檢查 `git status`、遠端更新狀態與最近 commit。
3. 回報目前狀態與建議下一步；**不自動 pull / commit / push**（待確認後執行）。

### 收工
1. **敏感資料檢查**：確認不含 API Key、Token、密碼、學生或個人隱私資料、私人本機磁碟路徑清單。
2. 更新 Obsidian 專案筆記（完成事項、下一步、踩坑紀錄）。
3. 僅在專案規則異動時更新 `ANTIGRAVITY.md`。
4. 檢查 `git status` 與 `git diff`，只 stage 本次相關檔案（避免無差別 `git add .`）。
5. Commit 並 push 至 GitHub `origin/main`（推送後 GitHub Pages 會自動更新上線）。

## 4. 公開倉庫資安紅線
- 不可提交 `.env`、金鑰檔案（`.key`、`.pem`、Firebase/GCP 憑證）或任何帳號密碼。
- 不可提交未去識別化之個人隱私資料或學生真名。
- 不可在公開檔案中硬編碼本機私人檔案路徑或內部系統敏感資訊。
