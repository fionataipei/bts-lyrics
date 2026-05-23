# BTS 歌詞翻譯總覽 — Zeabur 部署

純靜態單頁網站。流程：GitHub repo → push → Zeabur 連接 repo 自動部署。

## 一、把這個資料夾推到 GitHub

先在 GitHub 建立一個**空的** repo（不要勾 README），假設叫 `bts-lyrics-site`。
然後在這個資料夾打開終端機，逐行貼上：

```bash
git init
git add -A
git commit -m "Initial commit: BTS lyrics index"
git branch -M main
git remote add origin https://github.com/<你的GitHub帳號>/bts-lyrics-site.git
git push -u origin main
```

## 二、在 Zeabur 連接 repo 部署

1. 登入 https://zeabur.com
2. New Project → 選一個區域（建議離你近的，如 Hong Kong / Tokyo）
3. Add Service → Deploy from GitHub → 授權並選 `bts-lyrics-site`
4. Zeabur 會讀到 `zbpack.json`，自動辨識為 **Static** 靜態網站並部署
5. 部署完成後 → Networking / Domains → Generate Domain，產生一個 `xxx.zeabur.app` 的公開網址即可分享

## 三、之後用 chat 驅動更新

要新增歌詞或改內容時，跟我說一聲，我改好 `index.html` 後，你只要：

```bash
git add -A
git commit -m "update lyrics"
git push
```

Zeabur 偵測到 push 會自動重新部署，公開連結內容就更新了。

## 檔案說明
- `index.html`：網站主檔
- `zbpack.json`：告訴 Zeabur 這是靜態網站（output 為當前目錄）
- `.gitignore`：忽略 node_modules / .DS_Store
