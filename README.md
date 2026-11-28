# Star Grek 个人网站

## GitHub Pages

目标仓库为 `junzixiehui/junzixiehui.github.io`，默认分支为 `main`。
将本站文件放在仓库根目录，在 Settings → Pages → Build and deployment 选择 GitHub Actions。
首次启用后在 Actions 运行 GitHub Pages，或推送到 main 触发。
本地使用 Node.js 24，执行 npm install、npm run dev 或 npm run build。
首次成功安装后提交 package-lock.json，后续 CI 会使用 npm ci。

## 未来的文章工作流

- 新增文章时，在 `src/pages/posts/<slug>.md` 写入 Markdown。slug 使用小写字母、数字和连字符。更新时覆盖同一路径，保留原链接 `/posts/<slug>/`。
- 每篇文章的 YAML frontmatter 提供字符串字段 `title` 和 `date`，日期用带引号的 ISO 日期，例如 `"2026-11-28"`。配图可放在 `public/images/<slug>/`，正文使用 `/images/<slug>/...`。
- 工作流可以提交内容分支并发起 PR。PR 执行构建检查，合入 main 后发布。私密草稿留在公开仓库之外。
