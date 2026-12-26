# Z-oh-dream.github.io

我的个人主页源码，由 GitHub Pages 托管：<https://z-oh-dream.github.io>

纯静态 HTML + CSS，没有构建步骤，也没有任何依赖。

## 本地预览

直接用浏览器打开 `index.html` 即可。

## 修改与发布

1. 编辑 `index.html`（内容）或 `styles.css`（样式）
2. 提交并推送：

   ```bash
   git add .
   git commit -m "更新主页"
   git push
   ```

3. 推送后 GitHub Pages 会在约 1 分钟内自动部署

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `index.html` | 页面内容 |
| `styles.css` | 样式，配色集中定义在文件顶部的 CSS 变量里 |
| `favicon.svg` | 站点图标 |
| `.nojekyll` | 让 GitHub Pages 跳过 Jekyll 处理 |
