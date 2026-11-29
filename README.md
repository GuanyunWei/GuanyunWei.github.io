# 用 GitHub Pages 搭建个人主页

这个文件夹已经是一个可以直接上线的静态主页，不需要安装任何东西。

```
mygithub/
├── index.html    # 主页（内容、样式都在里面）
├── favicon.svg   # 浏览器标签页小图标
├── .nojekyll     # 告诉 GitHub Pages 不要用 Jekyll 处理
└── README.md     # 就是这份说明
```

## 0. 先搞清楚两种站点

| 类型 | 仓库名 | 访问地址 |
| --- | --- | --- |
| 个人主页（推荐） | `<用户名>.github.io` | `https://<用户名>.github.io` |
| 项目主页 | 任意仓库名 | `https://<用户名>.github.io/<仓库名>` |

下面的步骤按「个人主页」来，假设你的用户名是 `yourname`。

## 1. 在 GitHub 创建仓库

1. 打开 <https://github.com/new>。
2. **Repository name 必须是 `yourname.github.io`**（把 `yourname` 换成你的真实用户名，一个字都不能差）。
3. 选 **Public**（免费账号的 Pages 需要公开仓库）。
4. 不要勾选 “Add a README file” 等初始化选项，本地已经有文件了。
5. 点 **Create repository**。

## 2. 上传文件

### 方式 A：网页上传（不用命令行）

1. 在新仓库页面点 **Add file → Upload files**。
2. 把 `index.html`、`favicon.svg`、`.nojekyll` 拖进去。
3. 点 **Commit changes**。

> `.nojekyll` 在 macOS Finder 里是隐藏文件，按 `Cmd + Shift + .` 才会显示。
> 或者用网页的 **Add file → Create new file**，文件名填 `.nojekyll`，内容留空即可。

### 方式 B：本地 Git 推送

```bash
cd ~/Desktop/mygithub
git init
git add .
git commit -m "init: personal homepage"
git branch -M main
git remote add origin https://github.com/yourname/yourname.github.io.git
git push -u origin main
```

首次推送要认证，二选一：

```bash
# 推荐：用 GitHub CLI 登录一次即可
brew install gh
gh auth login
```

或者用 **Personal Access Token**：GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens，勾选该仓库的 `Contents: Read and write`，推送时把 token 当密码填。

## 3. 开启 Pages

1. 仓库 → **Settings → Pages**。
2. **Build and deployment → Source** 选 **Deploy from a branch**。
3. **Branch** 选 `main`，目录选 `/ (root)`，点 **Save**。
4. 等 1–3 分钟，访问 `https://yourname.github.io`。

第一次发布时 Actions 里会跑一个 `pages build and deployment`，变绿就说明成功了。

## 4. 改成你自己的内容

在 `index.html` 里搜索并替换这几处占位符：

- `你的名字` —— 你的名字或昵称（标题、正文、页脚）
- `yourname` —— 你的 GitHub 用户名（顶部按钮链接）
- `you@example.com` —— 你的邮箱（两处）
- `写代码，也写点有趣的东西。` —— 一句话简介
- 「关于我」两段文字
- 三张项目卡片：标题、描述、标签、链接（`href="#"` 换成真实地址）
- 头像：把 `<div class="avatar">你</div>` 换成
  `<img src="avatar.jpg" alt="头像">`，给 img 加上
  `style="width:100%;height:100%;object-fit:cover;border-radius:50%"`
  然后把 `avatar.jpg` 一起上传。

改完保存、提交、推送，约 1 分钟后自动更新。

## 5. 可选：自定义域名

1. 在仓库根目录新建文件 `CNAME`，内容只有一行：`www.yourdomain.com`。
2. 在域名服务商处添加记录：`CNAME` → `yourname.github.io`。
3. 回到 **Settings → Pages → Custom domain** 填入域名并保存，等证书签发后勾选 **Enforce HTTPS**。

## 6. 可选：用现成主题 / 框架

- **Jekyll 主题**：Settings → Pages → Theme 里直接选一个；或在根目录放 `_config.yml`，写 `theme: minima`，再用 `index.md` 写内容。用了 Jekyll 就去掉 `.nojekyll`。
- **Hugo / Astro / Vite**：本地构建出 `dist/`，把构建产物推到 `gh-pages` 分支，Pages 的 Source 选该分支；或者在 Source 里选 **GitHub Actions** 并添加对应的构建 workflow。
- **项目主页**：任意仓库都能开 Pages，地址是 `https://yourname.github.io/<仓库名>/`。

## 常见问题

- **打开是 404**：检查仓库名是否完全等于 `<用户名>.github.io`、仓库是否 Public、Pages 是否已经开启、是否等够了 1–3 分钟。
- **打开显示 README 而不是主页**：根目录没有 `index.html`，或者 Pages 的分支/目录选错了。
- **改了没生效**：看仓库 Actions 里最近一次部署是否成功；浏览器强制刷新（`Cmd + Shift + R`）；CDN 有几分钟缓存。
- **样式全丢了**：本模板样式内联在 `index.html` 里，一般不会丢；如果拆了 CSS 文件，注意路径大小写（GitHub 区分大小写）。
- **`.nojekyll` 传不上去**：用网页的 Create new file 直接建，文件名就是 `.nojekyll`。
- **私有仓库能开 Pages 吗**：免费账号不行，需要 Public 仓库（GitHub Pro 支持私有仓库发布 Pages）。
