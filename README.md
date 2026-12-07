# 松风阁 · 古风个人博客

一个极简古风风格的单页个人博客，使用纯 HTML / CSS / JavaScript 构建，无需任何依赖，可直接部署到 GitHub Pages。

## 自定义内容

打开 `index.html`，搜索并修改以下内容即可换成你自己的博客：

- `松风阁` —— 博客名称（标题、导航、印章、页脚等处）
- `hero-quote` —— 首页引用的诗句
- `post-card` —— 文章卡片（标题、日期、摘要、正文）
- `关于在下` —— 关于我的介绍文字
- `footer-quote` —— 页脚的座右铭

`style.css` 顶部的 `:root` 变量控制配色与字体，可按需调整。

## 本地预览

直接双击打开 `index.html`，或在目录下运行：

```bash
python -m http.server 8000
```

然后访问 http://localhost:8000

## 部署

推送到 `CXW165.github.io` 仓库的 `main` 分支后，在仓库 Settings → Pages 中选择 **Deploy from a branch**，源选择 `main` / `/root`，保存即可。

访问地址：https://cxw165.github.io
