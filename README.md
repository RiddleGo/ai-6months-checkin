# AI 学习计划打卡（6 个月 · 24 周）

单页 HTML：海思 NPU + 大模型 + 端云协同学习路线，本地 `localStorage` 持久化打卡与笔记。

## 使用

下载或克隆后双击打开 `ai-6months-checkin.html` 即可（无需构建）。

若托管在 GitHub Pages，可将仓库 Settings → Pages 的源设为分支根目录，并把该文件重命名为 `index.html`，或保留文件名通过 Raw/静态站访问。

## 推送到 GitHub（在本机执行）

1. 安装并登录 [GitHub CLI](https://cli.github.com/)：`gh auth login`
2. 在本目录执行：

```bash
cd d:\vibecoding\ai-6months-checkin
gh repo create ai-6months-checkin --public --source=. --remote=origin --push
```

若仓库已在网页上创建好：

```bash
git remote add origin https://github.com/<你的用户名>/<仓库名>.git
git branch -M main
git push -u origin main
```
