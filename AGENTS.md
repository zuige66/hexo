# AGENTS.md — 本仓库协作约定

面向在本仓库工作的 AI agent 与协作者。

---

## 一、跨仓库文章同步：`D:/Workplace/notes` → 本仓库

**背景**：`D:/Workplace/notes` 是 Obsidian 笔记库（独立 git 仓库），其中一部分文章会发布到本 Hexo 博客。两边是两份独立文件，**不会自动同步**，改了必须手动带过来。

### 1.1 判定标准：哪些 notes 文件算「博文」

唯一判据——**文件开头有 YAML frontmatter 且含 `title`，就是博文**。

两种形态都算博文：

- Hexo 风格：`title` `date` `tags` `categories` `description`
- Astro 风格（历史遗留）：`title` `pubDate` `slugId` `category` `draft`

没有 frontmatter 的一律是纯笔记，不进博客，不用管。

**这份清单会持续增长。** 每次在 notes 里干活、或每次新发一篇博文之后，都要扫一遍 notes，把新命中的文件登记到 1.2 的表格里。扫描命令：

```bash
python -c "
import os,re
root=r'D:/Workplace/notes'
for dp,dn,fn in os.walk(root):
    dn[:] = [d for d in dn if d not in ('.git','.workbuddy','.obsidian')]
    for f in sorted(fn):
        if not f.lower().endswith('.md'): continue
        p=os.path.join(dp,f); t=open(p,encoding='utf-8',errors='replace').read()
        if t.startswith('---') and re.search(r'^title:\s*\S', t[:1000], re.M):
            print(os.path.relpath(p,root).replace(chr(92),chr(47)))
"
```

### 1.2 已知清单

表格随扫描结果增补。状态列含义：**已同步** = 两边内容一致；**待同步** = notes 已改、博客未跟上。

| notes（源头） | hexo（`source/_posts/`） | frontmatter | 状态 |
| :--- | :--- | :--- | :--- |
| `服务器学习/服务器入门完整流程.md` | `server-getting-started.md` | Hexo 风格 ✅ | 已同步（2026-12-05） |
| `课内/校内信息.md` | `2026-12-01-campus-office-guide.md` | Astro 风格（`pubDate`/`slugId`/`draft`） | 待核对 |
| `英语学习/markdown-guide.md` | `markdown-guide.md` | 无（历史同源） | 待同步 |
| `英语学习/六级翻译真题精讲.md` | `2026-11-20-cet6-translation-guide.md` | 无（历史同源） | 待同步 |

说明：后两篇在笔记库中没写 frontmatter，但确实是博客文章的源头（博客版多出发布层加工）。建议给 notes 侧补上 frontmatter，之后就能被扫描命令自动纳入判定。

### 1.3 同步怎么做

1. **先比对**，不要直接覆盖：

   ```bash
   git diff --no-index "D:/Workplace/notes/路径.md" "D:/Workplace/hexo/source/_posts/文章.md"
   ```

   中文路径必须加引号；命令返回 1 是「有差异」的正常信号，不是失败。

2. **判定差异性质**再决定合并方式：
   - 差异只在 notes 侧（笔记里新写/重写的内容）→ 把改动合并进博客文章。
   - 差异含博客侧独有内容 —— frontmatter、配图、下载包（如 `source/downloads/` 里的 ZIP）、站内链接、去第二人称的文风、中文编号章节 → **保留**，不因同步而丢失。
   - 两边都改动过且无法判断取舍 → **先问 zuige**，不要擅自覆盖任何一边。

3. **完全重写的情况**（如 2026-12-05 的《服务器入门完整流程》）：notes 新版已带完整 Hexo frontmatter、且博客版无独有素材时，可整篇替换；替换后人工过一遍 FM 字段（`categories`/`tags`/`description` 是否仍需调整）。

4. **生成验证**（改 frontmatter 或正文后必须全量）：

   ```bash
   rm -f db.json && npx hexo generate
   ```

   确认无报错、目标文章 HTML 已生成。不要用 `hexo clean`（会删 `public/`，易触沙箱批量删除阈值）。

5. **两个仓库各自提交**：
   - notes 仓库：提交笔记改动（它有自己的远端与 Obsidian 三端同步，别动 `.obsidian/workspace*.json`）。
   - 本仓库：提交文章改动并 `git push origin main`，由 Actions 自动生成并推 `gh-pages`。不要在本地同时跑 `hexo generate -d`，避免与 Actions 互相覆盖。

### 1.4 红线

- **notes 的原文内容不改写、不增删**（frontmatter 除外）。要润色文风只在博客侧改，笔记库保留原始记录。
- 不要仅凭文件名相似就认定同源；以内容比对为准。
- 不要把没有 frontmatter 的笔记当成博文发布。
- 同一篇文章不要在两个仓库各改一半、最后只提交一边。
- 同步结论（谁改了、怎么合的）要写进 `D:/Workplace/hexo/.workbuddy/memory/` 当日日志。

---

## 二、本仓库其他既有约定

- 改 `_config.fluid.yml` 或文章 front-matter 后，增量 `hexo generate` 不生效（Hexo 只按源文件 hash 判重，不跟踪主题配置）。必须 `rm -f db.json` 后全量生成。
- 自定义 JS/CSS **不需要**手动 bump `?v=N`：`scripts/asset-version.js` 按文件内容 md5 自动注入版本号（主题自带脚本也覆盖）。但新增资源仍要在 `_config.fluid.yml` 的 `custom_js` / `custom_css` 里登记，否则不会加载。
- 分支：`main` 是源码，`gh-pages` 是线上静态站，由 Actions 写入。**不要删 `gh-pages`**，本地也不要建它的跟踪分支。
- 文章原文（尤其日记类）逐字不改；需要逐句换行时用行尾两空格或 `<br>`。
- 部署是否成功，看 `https://raw.githubusercontent.com/zuige66/hexo/gh-pages/...`，不要靠带随机参数的线上 URL 判断（CDN 会命中缓存）。
