# roxy-notes

我的公开学习笔记站，记录 AI Agent、NLP / 大语言模型与工程实践笔记。

- **在线阅读**：https://roxyxu151.github.io/roxy-notes/
- **技术栈**：Obsidian + Quartz v5 + GitHub Pages（GitHub Actions 自动构建部署）

## 日常更新方式

1. 用 Obsidian 打开本仓库的 `content/` 目录编写或整理 Markdown 笔记。
2. 推送到 `main` 分支，GitHub Actions 会自动触发构建并更新线上页面：

```bash
git add content/
git commit -m "notes: update notes"
git push
```

## 本地预览（可选）

```bash
npm install --engine-strict=false
npx quartz plugin install
npx quartz build --serve
```
