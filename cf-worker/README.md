# 自建评论区部署指南（Cloudflare Workers + D1）

把博客的评论/留言从 Giscus（GitHub Discussions）迁到自建后端：**访客无需 GitHub 账号，填昵称 + 选填邮箱即可评论**，由 Cloudflare Turnstile 挡机器人。

## 架构

```
浏览器（博客页面）
  │  GET  /api/comments?path=/guestbook/    读评论
  │  POST /api/comments  {昵称,邮箱,内容,Turnstile token}   发评论
  ▼
Cloudflare Worker（你的 Worker 名）
  │  D1 数据库 comments 表
  ▼
评论数据（留在本仓库之外，属于你自己的 CF 账号）
```

- 后端代码：`src/`（含单元测试 `test/`）
- 前端代码：`source/js/cf-comments.js` + `source/css/cf-comments.css`
- 主题接入：`themes/fluid/layout/_partials/comments/cf_comments.ejs`
- 配置项：`_config.fluid.yml` 的 `cf_comments` 段

## 第一步：创建 D1 数据库

需要本机装 Node.js 和 npm（或用 npx）：

```bash
cd cf-worker
npx wrangler login
npx wrangler d1 create my-comments
```

命令会输出一个 `database_id`，把它填进 `wrangler.toml` 里 `database_id` 的位置。然后建表：

```bash
# 本地开发库（可选）
npx wrangler d1 execute my-comments --local --file=schema.sql
# 线上库（必须）
npx wrangler d1 execute my-comments --remote --file=schema.sql
```

## 第二步：配置 Turnstile（人机验证）

1. 打开 https://dash.cloudflare.com → 选中你的域名 → 安全 → Turnstile → 添加站点；
2. 域名填你的博客域名，可以选「非交互式小部件」；
3. 记下两把密钥：
   - **站点密钥 Site Key**：公开，填到 `_config.fluid.yml` 的 `cf_comments.site_key`；
   - **密钥 Secret Key**：私密，用命令写入 Worker：

```bash
cd cf-worker
npx wrangler secret put TURNSTILE_SECRET
# 粘贴 Secret Key 后回车
```

> 本地测试可以两把都不填：Worker 在 `TURNSTILE_SECRET` 为空时跳过校验。但**上线前务必配上**，否则会被机器人灌水。

## 第三步：部署 Worker

```bash
cd cf-worker
npm test          # 可选但建议
npx wrangler deploy
```

部署成功后会输出 Worker 域名，类似 `https://my-comments.<你的账号名>.workers.dev`。

**推荐同域 API**：把 Worker 绑到博客域名的 `/api/*` route（`wrangler.toml` 的 `[[routes]]`），前端 `_config.fluid.yml` 填相对路径：

```yaml
cf_comments:
  api: /api
  site_key: 上面拿到的 Site Key
  page_size: 20
```

> 新子域的 CNAME 在教育网等网络里同步可能长时间滞后，浏览器报 `Failed to fetch`（服务端其实是好的）。同域 `/api` 没有这个问题，也没有 CORS 麻烦。
> `wrangler.toml` 的 `ALLOWED_ORIGINS` 要填你的博客域名；改了域名记得同步改再 deploy。
> 国内直接访问 `*.workers.dev` 经常超时，绑定自有域名走 CF 线路可解决。

最后把 `_config.fluid.yml` 里 `post.comments.enable` / `links.comments.enable` 改为 `true`，`rm -f db.json && npx hexo generate` 全量生成。

## 管理评论（删垃圾 / 屏蔽 / 恢复）

先设置管理令牌（只需一次）：

```bash
npx wrangler secret put MODERATION_TOKEN
# 自己起一个随机字符串
```

然后（把 `TOKEN` 换成你设的值，`ID` 换成评论 id）：

```bash
# 删除（标记为 deleted，前端不可见，但数据库保留）
curl -X DELETE https://<你的 Worker 域名>/api/admin/ID \
  -H "Authorization: Bearer TOKEN"

# 标记垃圾
curl -X PATCH https://<你的 Worker 域名>/api/admin/ID \
  -H "Authorization: Bearer TOKEN" -H "Content-Type: application/json" \
  -d '{"status":"spam"}'

# 恢复
curl -X PATCH https://<你的 Worker 域名>/api/admin/ID \
  -H "Authorization: Bearer TOKEN" -H "Content-Type: application/json" \
  -d '{"status":"approved"}'
```

也可以直接用 D1 SQL：`npx wrangler d1 execute my-comments --remote --command "UPDATE comments SET status='deleted' WHERE id=123"`

## 接口一览

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | `/api/comments?path=/guestbook/&page=1&limit=20` | 读评论（只返回 approved） |
| POST | `/api/comments` | 发评论（Turnstile + 蜜罐 + 限流） |
| PATCH | `/api/admin/:id` | 标记 approved / spam |
| DELETE | `/api/admin/:id` | 软删除 |
| GET | `/api/health` | 健康检查 |

## 安全设计

- **Turnstile**：每次发评论必须在 Worker 端校验 token，前端绕过无效；
- **蜜罐字段**：隐藏的 `website` 字段，机器人填了就假装成功但不入库；
- **限流**：同一 IP 每 10 分钟最多 5 条（IP 只存 SHA-256 哈希，不存原文）；
- **输入校验**：昵称 40 字、邮箱格式、内容 2000 字上限，控制字符过滤；
- **XSS**：前端渲染先 HTML 转义，再白名单 Markdown（代码块 / 粗体 / 斜体 / 链接）；
- **邮箱不公开**：接口从不返回 `email` 字段；
- **CORS**：`ALLOWED_ORIGINS` 白名单，只允许博客域名调用。

## 前端踩坑记录

- **按钮不可见**：Fluid 把 `--button-bg-color` 设成 `transparent`，主按钮用它做底色会白字透明底等于隐形。`cf-comments.css` 里 `button[type="submit"]` 必须写死 `background: #167bb3`。悬停「加载更多」也不能配白字（浅色主题 hover 底色是 `#f8f9fa`）。
- **别用浏览器原生校验**：表单带 `novalidate`、输入框不带 `required`，校验在 `submit()` 里按顺序做，出错加 `.cfc-invalid` 描红 + 文案写进 `.cfc-msg`。`.cfc-msg` 小屏不能 `display: none`，否则看不到校验原因。
- **悬浮按钮溢出**：`.cfc-editor` 高度必须严格等于 textarea——textarea 的 `margin-bottom` 挪到父容器，并设 `display: block` 去掉行盒下沿空隙。
- **暗色代码块**：bootstrap reset 给 `pre` 写死 `color: #212529`，`.cfc-text pre` 要显式 `color: var(--text-color)`。
- **软导航清态**：`replyTo` / `turnstileToken` 是模块级变量，`init()` 里要重置，并 `turnstile.remove()` 旧 widget 再重建，否则跨页回复会挂错评论。
- **头像兜底**：`<img>` 带 `data-initial`，`error`（含 `img.complete && naturalWidth === 0`）时替换成字母色块，避免外链头像拉不到时破图。
- **提示文案**：输入框 placeholder 只写「支持 Markdown 格式」，不列举具体语法，避免和实际白名单对不上。

## 回退方案

如需退回 Giscus：把 `_config.fluid.yml` 里 `post.comments.type` 和 `links.comments.type` 改回 `giscus`，`source/guestbook/index.md` 的 `comment:` 也改回 `giscus`，然后 `rm -f db.json && npx hexo generate`。Giscus 配置段仍保留在 `_config.fluid.yml` 里。
