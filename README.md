# 学习打卡单页（6 个月 AI + 15 天算法）

- **`ai-6months-checkin.html`**：海思 NPU + 大模型 + 端云协同，24 周路线，含笔记与周切换。
- **`algo-15days-checkin.html`**：15 天算法考试通关（LeetCode 中等 + 软件设计），按三阶段分组。

两个页面顶栏可互相跳转；数据分别存于不同 `localStorage` 键，互不影响。

## 使用

下载或克隆后双击对应 HTML 即可（无需构建）。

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
