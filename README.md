# Anti運作區 (`anti-workspace`)

AntiGravity 個人運作與專案整合入口區，採用 **GitHub Public Repo + GitHub Pages** 自動部署，支援多台電腦安全協作與即時上線展示。

- **線上入口（GitHub Pages）**：https://coolman1024cool-man.github.io/anti-workspace/
- **GitHub 倉庫**：https://github.com/coolman1024cool-man/anti-workspace

---

## 目錄結構

```text
anti-workspace/
├── index.html        # GitHub Pages 公開首頁入口
├── ANTIGRAVITY.md    # AI Agent 規則與跨電腦協作 SOP
├── README.md         # 專案說明文件
└── .gitignore        # 忽略本機暫存、虛擬環境與敏感金鑰
```

---

## 跨電腦快速啟用

### 第一次在另一台電腦使用
```bash
git clone https://github.com/coolman1024cool-man/anti-workspace.git
cd anti-workspace
```
> ⚠️ 請將專案放在**純本機磁碟**（如 `D:\Anti運作區`），**切勿放進 Google Drive / OneDrive 同步資料夾**。

### 日常同步
- **開工前**：`git pull`（拉取雲端最新版本）
- **收工時**：確認無敏感資訊後 `git add <檔案>` → `git commit -m "..."` → `git push`

---

## 部署方式

本專案啟用 **GitHub Pages**（部署來源：`main` 分支根目錄 `/`）。每次將更新推送到 `main` 分支後，線上頁面會自動重新建置與發布。
