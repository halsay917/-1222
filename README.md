# 调休看板部署包

这个目录可以直接部署成静态站点。

## 文件
- `index.html`
- `comp-time-tracker.html`

## 部署方式
1. 把 `outputs/` 目录整体上传到 Vercel、Netlify 或 GitHub Pages。
2. 确保站点根目录有 `index.html`。
3. 打开后就能访问调休看板。

## 说明
- 页面数据使用浏览器本地存储。
- 不接数据库时，不同人看到的是各自浏览器里的数据。
