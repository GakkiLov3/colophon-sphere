# Astro Sphere · Colophon 主题演示站

> 在线演示：<https://gakkilov3.github.io/colophon-sphere/> · 主仓库：[Colophon](https://github.com/GakkiLov3/colophon) · 主题源码：[colophon-themes/themes/sphere](https://github.com/GakkiLov3/colophon-themes/tree/main/themes/sphere) · [Releases](https://github.com/GakkiLov3/colophon/releases)
> 这是 Colophon 的 Astro Sphere 官方主题演示站，展示大标题单页叙事、当前主题契约、`/notes/` 小笺热力图与多语言外壳；内容为林小满的「半满」示例站，与其它主题示例站共享同一份中英双语内容（文章、作品、小笺与关于页），只展示主题差异。

- Colophon adaptation of [Astro Sphere](https://github.com/markhorn-dev/astro-sphere) by Mark Horn (MIT).
- 内容位置遵循 Colophon 内容契约（0.4+，当前与 Colophon 0.5.8 配套）：扁平 `src/content/posts/*.md`、`src/content/projects/*.md`、`src/content/notes/*.md`（小笺无 tags）、`src/content/spec/about.md`（译文 `about.<locale>.md`）、逐条多语言文章 / 作品的 `<slug>.<locale>.md` 译文与 `src/data/{profile,site}.json`。
- `/notes/` 展示单色 53 周活动热力图，点击有内容的日期格跳到当天时间线；无 JavaScript 时内容也可见，并遵循 `prefers-reduced-motion`。
- 共享 head、i18n、Markdown、analytics、URL 安全与 notes 实现来自 `colophon-themes/_shared`，在本仓库的 `src/_colophon/` 中保持同步，不直接手改。
- 本地预览：`npm ci && npm run dev`；构建检查：`SITE_URL=https://example.com BASE_PATH=/ npm run build`。
- 主题契约：[THEMES.md](https://github.com/GakkiLov3/colophon-themes/blob/main/THEMES.md) · 贡献：[CONTRIBUTING.md](https://github.com/GakkiLov3/colophon-themes/blob/main/CONTRIBUTING.md)

## 如何拥有同款站点

打开 <https://colophonapp.pages.dev/app/>，用自己的 GitHub 账号登录，在主题里选择 **Astro Sphere**，写下自己的内容并发布。也可以把提示词复制给你的 AI Agent，通过 Colophon MCP 维护站点。

## 许可

主题代码沿用上游 MIT 许可（见 `LICENSE`）；你写的内容归你自己。
