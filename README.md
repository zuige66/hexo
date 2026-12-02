# Hexo 博客模板

基于 [Hexo](https://hexo.io/) + [Fluid 主题](https://github.com/fluid-dev/hexo-theme-fluid) 的个人博客模板，在原生 Fluid 基础上增加了一批定制功能。**本仓库已移除原站点的全部文章与个人信息，开箱即可改成你自己的博客。**

## 定制功能一览

| 功能 | 说明 |
|---|---|
| 云间列车 Banner | 全站 WebGL 动态头图（云海中的列车），自动降级 / 自动暂停 |
| 订阅朋友圈 | 友链页展示带 RSS 友链的最新文章卡片流，GitHub Actions 每日自动抓取 |
| 动态（Moments） | 短句 / 牢骚，与文章共用归档页，顶部按钮切换 |
| 自建评论区 | 独立留言页 + 友链页评论，走 Cloudflare Workers + D1，访客免登录（模板默认关闭，见下） |
| 数学公式 / Mermaid | 按文章 front-matter 按需加载，流程图默认黑白灰配色 |
| 软导航 | 站内非文章页切换不重载页面，Banner 动画跨页续接 |
| 明暗双模式 | Fluid 自带，已调好配色 |

定制代码集中在：

- `source/js/` —— `cloud-sea.js`（Banner）、`azure-sea.js`（蓝天白云备选场景，改 `custom_js` 一行切换）、`soft-nav.js`（软导航）、`moments.js`（动态）、`cf-comments.js` / `hover-intent.js` / `links-copy.js` / `site-interactions.js`
- `source/css/` —— `site-motion.css`（Banner/友链/朋友圈样式）、`cf-comments.css`、`moments.css`、`home-sidebar.css`
- `themes/fluid/layout/` —— `links.ejs` / `guestbook.ejs` / `_partials/comments/cf_comments.ejs` 等定制模板
- `scripts/` —— `asset-version.js`（静态资源自动加内容 hash 版本号）、`math-protect.js` / `exclude-home.js`
- `cf-worker/` —— 自建评论区的 Worker 后端 + D1 建表 + 部署说明
- `tools/circle_fetch.py` + `.github/workflows/circle.yml` —— 朋友圈抓取

## 快速开始

```bash
git clone -b template <仓库地址>
cd <仓库目录>
pnpm install        # 安装依赖
hexo server         # 本地预览 http://localhost:4000
```

## 使用前必改（占位值清单）

仓库里所有 `Your Name` / `example.com` 都是占位值，按下表替换：

| 文件 | 配置项 | 说明 |
|---|---|---|
| `_config.yml` | `title` / `author` | 站点名与作者名 |
| `_config.yml` | `url` | 你的站点域名 |
| `_config.yml` | `deploy.repo` | 部署仓库，如 `git@github.com:<用户名>/<用户名>.github.io.git` |
| `_config.fluid.yml` | `navbar.blog_title` | 导航栏标题 |
| `_config.fluid.yml` | `index.slogan.text` | 首页副标题（打字机效果显示） |
| `_config.fluid.yml` | `about.*` | 关于页头像 / 昵称 / 简介 / 社交图标 |
| `_config.fluid.yml` | `links.items` | 友链列表（示例有两条，格式照抄） |
| `_config.fluid.yml` | `links.custom.content` | 友链页底部「申请友链」文案 |
| `source/about/index.md` | 正文 | 关于页内容 |
| `source/_posts/hello-world.md` | —— | 示例文章，学会后删除 |
| `_config.fluid.yml` | `cf_comments.api` / `cf_comments.site_key` | 自建评论区：Worker 地址（同域用 `/api`）与 Turnstile 站点密钥；未部署前保持 `comments.enable: false` |
| `cf-worker/wrangler.toml` | `database_id` / `ALLOWED_ORIGINS` / `[[routes]]` | D1 数据库 ID、博客域名、Worker 路由，详见 `cf-worker/README.md` |

## 启用评论

模板默认 `post.comments.enable: false` / `links.comments.enable: false`，**不渲染评论框、不报错**。两条路子：

**A. 自建评论区（默认配置，推荐）**：访客无需 GitHub 账号，填昵称即可留言。按 `cf-worker/README.md` 创建 D1、配置 Turnstile、部署 Worker，把 `_config.fluid.yml` 的 `cf_comments.api`（同域填 `/api`）和 `site_key` 填好，再把两个 `comments.enable` 改为 `true`。留言板页与友链页会自动生效。

**B. giscus**：仓库设为公开、开启 **Discussions**、安装 [giscus App](https://github.com/apps/giscus)，到 [giscus.app](https://giscus.app/) 生成四个参数填进 `giscus` 段，然后把 `post.comments.type` / `links.comments.type` 和 `source/guestbook/index.md` 的 `comment:` 都改回 `giscus`。

## 启用「订阅朋友圈」

1. 在 `_config.fluid.yml` 的 `links.items` 给目标友链加 `rss` 字段；
2. 在仓库根目录 `circle-feeds.json` 登记该源（`name` / `link` / `rss` / `avatar` 与友链项保持一致）；
3. 运行 `python tools/circle_fetch.py` 生成 `source/circle/circle.json`；
4. GitHub 仓库开启 Actions 后，`.github/workflows/circle.yml` 会每日自动抓取并写回最新数据。

只想用友链、不用朋友圈：`circle-feeds.json` 保持空数组 `[]` 即可，友链页只显示标题不显示卡片，属正常现象。彻底不需要可删除 `.github/` 目录（或仓库 Settings → Actions → Disable），否则未配置 `DEPLOY_KEY` 的定时任务会每日运行失败。

## 常用命令与缓存坑

```bash
hexo new "标题"      # 新建文章
hexo generate        # 生成静态文件
hexo server          # 本地预览
hexo deploy          # 部署到 GitHub Pages
```

**缓存坑（重要）**：Hexo 增量生成只跟踪源文件变化，**不跟踪 `_config.fluid.yml` 等主题配置**。改了主题配置（菜单、友链、评论开关等）后页面不更新，不是配置写错了，执行：

```bash
rm -f db.json && hexo generate
```

`source/js/`、`source/css/` 的改动**不用手动 bump 版本号**：`scripts/asset-version.js` 会在构建时按文件内容 hash 自动把 `?v=N` 换成 `?v=<hash>`，全站 HTML 随之重写。但**新增** CSS/JS 文件仍要登记进 `custom_js` / `custom_css`，否则页面不会引用。

## 部署到 GitHub Pages

1. `_config.yml` 的 `deploy.repo` 填你的仓库；
2. `hexo generate && hexo deploy` 推送到 `gh-pages` 分支；
3. 仓库 Settings → Pages → Source 选 `gh-pages` 分支；
4. 自定义域名：把域名 CNAME 到 `<用户名>.github.io`，并在 `source/` 放 `CNAME` 文件（内容为你的域名，原站的 CNAME 已随模板移除）。

## 目录结构

```
├── _config.yml            # Hexo 主配置（标题/作者/域名/部署）
├── _config.fluid.yml      # Fluid 主题配置（含大量占位注释）
├── scaffolds/             # 文章模板
├── scripts/               # 构建期脚本（资源版本号 / 数学公式保护）
├── cf-worker/             # 自建评论区后端（Cloudflare Workers + D1）
├── source/
│   ├── _posts/            # 文章（模板仅含 1 篇示例）
│   ├── _data/moments.yml  # 动态数据
│   ├── about/             # 关于页
│   ├── guestbook/         # 留言板页
│   ├── links/             # 友链页
│   ├── js/                # 定制 JS
│   ├── css/               # 定制 CSS
│   ├── img/               # 图片（头像 default.png 等由主题提供）
│   └── circle/            # 朋友圈数据（由脚本生成）
├── tools/circle_fetch.py  # 朋友圈抓取脚本
└── themes/fluid/          # Fluid 主题（含本站定制，非 submodule）
```

## 许可证与署名

- **Fluid 主题**：[MIT License](https://github.com/fluid-dev/hexo-theme-fluid/blob/main/LICENSE)，© Fluid-dev；
- **云间列车 Banner**：改编自 Shadertoy 作品 [Up in the Cloud Sea](https://www.shadertoy.com/view/Ndc3zl)（原作 mdb，单 Pass 移植 Tyson Zhou，**CC BY-NC-SA 3.0**）。该 Banner 的使用/修改/再分发必须保留页脚署名（`_config.fluid.yml` 的 `footer.content`，请勿删除）、不得商用、衍生作品需以相同协议共享；
- 模板中的其余定制代码可自由使用。

## 常见问题

**Q：改了配置没生效？**
A：见上文「缓存坑」，`rm -f db.json && hexo generate`。

**Q：Banner 是静态图？**
A：说明浏览器不支持 WebGL2 或开启了「减弱动效」，脚本已自动回退静态头图，属预期行为。

**Q：手机端效果？**
A：Banner 已对移动端降分辨率优化；朋友圈卡片固定三列布局。

**Q：想删掉某个定制功能？**
A：删 `_config.fluid.yml` 中对应的 `custom_js` / `custom_css` 行即可（菜单项在 `navbar.menu` 中增删）。
