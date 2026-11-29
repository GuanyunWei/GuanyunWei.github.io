# guanyunwei.github.io

个人主页源码：纯 HTML / CSS，没有构建步骤，改完推送即可上线。
访问地址：<https://guanyunwei.github.io>

```
.
├── index.html    # 主页（内容都在这里）
├── styles.css    # 样式（配色、字体、间距）
├── favicon.svg   # 浏览器标签页图标（WG 字母标）
├── 404.html      # 找不到页面时的提示页
├── .nojekyll     # 告诉 GitHub Pages 不要用 Jekyll 处理
└── README.md     # 这份说明
```

## 改内容

全部在 `index.html` 里，从上往下就是页面顺序：

| 位置 | 改什么 |
| --- | --- |
| `<title>` / `og:` 标签 | 浏览器标签页和分享卡片的标题 |
| `.hero` | 名字、头衔、一句话简介、Email / GitHub 链接 |
| `#about` | 关于我（两段自我介绍） |
| `#research` | 三张研究方向卡片（标题、描述、标签） |
| `#teaching` | 教学介绍 |
| `#contact` | 联系方式 |

其他常用改动：

- **加头衔的单位**：把 `.role` 改成
  `Associate Professor<span class="sep">·</span>Bioinformatics<span class="sep">·</span>XX 大学`
- **加 Google Scholar / ORCID**：`index.html` 里 `.links` 中有被注释掉的两行，删掉注释、填上自己的地址。
- **换配色**：`styles.css` 顶部 `:root` 里的变量，改 `--accent` 就换了主色。深色模式在同一处下面的 `@media (prefers-color-scheme: dark)`。
- **换图标**：直接替换 `favicon.svg`；或者做一张 `avatar.jpg` 放到根目录，在 `.hero` 里加
  `<img class="avatar" src="avatar.jpg" alt="">`，再在 CSS 里加
  `.avatar{width:88px;height:88px;border-radius:50%;object-fit:cover;margin-bottom:22px}`。

## 本地预览

不用装任何东西，双击 `index.html` 就能看。
想模拟真实服务器环境：

```bash
cd ~/Desktop/mygithub
python3 -m http.server 8000
# 然后浏览器打开 http://localhost:8000
```

## 更新上线

```bash
cd ~/Desktop/mygithub
git add -A
git commit -m "更新内容"
git push
```

GitHub Pages 大约 1 分钟后自动重新发布。强制刷新（`Cmd + Shift + R`）能看到最新版。

## 发布设置（已完成一次即可）

1. 仓库 **Settings → Pages**。
2. **Source** 选 **Deploy from a branch**。
3. **Branch** 选 `main`，目录 `/ (root)`，保存。
4. 等 1–3 分钟，`https://guanyunwei.github.io` 生效。

> 仓库名必须是 `guanyunwei.github.io`（精确等于 `<用户名>.github.io`），且为 **Public**，
> 否则地址不会生效。

## 常见问题

- **改完没生效**：看仓库 **Actions** 里最近一次 `pages build and deployment` 是否变绿；浏览器强刷。
- **打开显示 404**：检查仓库名拼写、仓库是否 Public、Pages 是否已开启。
- **样式丢了**：`styles.css` 必须和 `index.html` 在同一目录，文件名大小写要一致（GitHub 区分大小写）。
- **想加博客文章**：可以再建 `posts/` 目录放静态 HTML，或者改用 Jekyll / Astro（那就删掉 `.nojekyll`）。
