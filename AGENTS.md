# AGENTS.md — 本仓库协作约定

面向在本仓库工作的 AI agent 与协作者。

---

## 一、跨仓库文章同步：`D:/Workplace/notes` ⇄ 本仓库（双向）

**权威规则在 `D:/Workplace/notes/AGENTS.md` 第三节**，本节只保留博客侧的执行要点。两份文档冲突时以 notes 侧为准，并立即修正本节。

**背景**：`D:/Workplace/notes` 是 Obsidian 笔记库（独立 git 仓库，多端实时同步），其中一部分文章会发布到本 Hexo 博客。两边是两份独立文件，**不会自动同步**，靠「探测 → 拉齐 → 改 → 融合」的流程手工维护：

- **改博客文章前**，先跑 notes 侧 3.3 的探测命令，确认笔记库那边没在你不知道的时候改过同一段；有就先融合再动手。
- **改笔记库文章时**，agent 默认把改动推进到本仓库（自动），只有遇到不可判冲突、要删博客独有素材、或要改标题/slug 时才停下来问 zuige。

### 1.1 判定标准：哪些 notes 文件算「博文」

**注意：只靠 frontmatter 会漏。** `英语学习/六级翻译真题精讲.md` 没有 frontmatter 却是本仓库 `2026-11-20-cet6-translation-guide.md` 的源头。判定按优先级：

1. **notes 侧 `AGENTS.md` 3.2 的对应表**——命中即认定，权威。
2. frontmatter 含 `title`，且与本仓库某篇标题高度一致。
3. 文件名/正文高度重合——人工比对确认后，补登记到 notes 侧对应表。

两种 frontmatter 风格并存：

- Hexo 风格：`title` `date` `tags` `categories` `description`
- Astro 风格（历史遗留）：`title` `pubDate` `slugId` `category` `draft`

没有以上特征的一律是纯笔记，不进博客，不用管。

**这份清单会持续增长。** 每次在 notes 里干活、或每次新发一篇博文之后，都要扫一遍 notes，命中项补登记到 notes 侧 3.2 表（本仓库 1.2 只做镜像）。扫描命令（仅供参考，不能替代对应表）：

```bash
python - <<'PY'
import os, re
root = r'D:/Workplace/notes'
for dp, dn, fn in os.walk(root):
    dn[:] = [d for d in dn if d not in ('.git', '.workbuddy', '.obsidian')]
    for f in sorted(fn):
        if not f.lower().endswith('.md'):
            continue
        p = os.path.join(dp, f)
        t = open(p, encoding='utf-8', errors='replace').read()
        if t.startswith('---') and re.search(r'^title:[ \t]*\S', t[:1000], re.M):
            print(os.path.relpath(p, root).replace(os.sep, '/'))
PY
```

**两个坑（2026-12-05 实测）**：

1. 必须用 heredoc 形式 `python - <<'PY'`；写成 `python -c "..."` 同样会坏。
2. **命令里不要写 `\s`**：本机 shell 会把它改写成 `/s`，正则静默失效、输出为零。用 `[ \t]` 字符类代替。正则一旦出现「应该匹配却零输出」，先怀疑这一点；复杂脚本直接落成 `.py` 文件再跑。

### 1.2 已知清单（镜像，2026-12-05 探测）

权威表在 `D:/Workplace/notes/AGENTS.md` 3.2，状态由探测得出。状态列含义：**已同步** = 两边内容一致；**有差异** = 需按 1.3 处理。

| notes（源头） | hexo（`source/_posts/`） | 差异 | 状态 |
| :--- | :--- | :--- | :--- |
| `服务器学习/服务器入门完整流程.md` | `server-getting-started.md` | 0 | 已同步 |
| `英语学习/markdown-guide.md` | `markdown-guide.md` | +63 / −0 | 有差异：本仓库侧多 frontmatter 与发布层内容 |
| `英语学习/六级翻译真题精讲.md` | `2026-11-20-cet6-translation-guide.md` | +87 / −37 | 有差异：需人工融合，下次改动前先处理 |
| `课内/校内信息.md` | `2026-12-01-campus-office-guide.md` | +8 / −6 | 有差异：疑似 frontmatter 字段不同 |
| `英语学习/六级作文真题与模板.md` | `cet6-writing-guide.md` | 发布层差异 | 已同步：仅前言/下载区/内链改动，正文逐字一致 |

注意：`source/_posts` 现有 25 篇，其中 20 篇没有 notes 源头，属于本仓库独有，**不要反向塞回笔记库**。

### 1.3 同步怎么做

0. **先探测、先拉齐**。跑 `notes/AGENTS.md` 3.3 的命令，看目标文章两边是否有差异、哪边更新过。对面有未合并内容时，**先融合，再改**——不允许带着未处理的分叉继续往前改。

1. **先比对**，不要直接覆盖：

   ```bash
   git diff --no-index "D:/Workplace/notes/路径.md" "D:/Workplace/hexo/source/_posts/文章.md"
   ```

   中文路径必须加引号；命令返回 1 是「有差异」的正常信号，不是失败。

2. **判定差异性质**再决定合并方式：
   - 差异只在 notes 侧（笔记里新写/重写的内容）→ 把改动合并进博客文章。
   - 差异含博客侧独有内容 —— frontmatter、配图、下载包（如 `source/downloads/` 里的 ZIP）、站内链接、去第二人称的文风、中文编号章节 → **保留在本仓库，不回灌笔记库**。
   - 差异含博客侧的**内容级**改动（纠错、补段落、修事实）→ 回灌 notes，让笔记库与博客正文一致。
   - 两边都改过同一段且无法判断取舍 → **先问 zuige**，附两边原文，不要擅自覆盖任何一边。

3. **完全重写的情况**（如 2026-12-05 的《服务器入门完整流程》）：notes 新版已带完整 Hexo frontmatter、且博客版无独有素材时，可整篇替换；替换后人工过一遍 FM 字段（`categories`/`tags`/`description` 是否仍需调整）。

4. **图片必须搬**：notes 侧 `assets/<笔记名>/x.png` 的相对路径在博客里会裂。拷到 `source/img/<slug>/`，正文改成 `/img/<slug>/x.png`（绝对路径），详见 notes/AGENTS.md 3.6。

5. **生成验证**（改 frontmatter 或正文后必须全量）：

   ```bash
   rm -f db.json && npx hexo generate
   ```

   确认无报错、目标文章 HTML 已生成。不要用 `hexo clean`（会删 `public/`，易触沙箱批量删除阈值）。

6. **两个仓库各自提交**：
   - notes 仓库：提交笔记改动（它有自己的远端与 Obsidian 三端同步，别动 `.obsidian/workspace*.json`）。
   - 本仓库：提交文章改动并 `git push origin main`，由 Actions 自动生成并推 `gh-pages`。不要在本地同时跑 `hexo generate -d`，避免与 Actions 互相覆盖。

### 1.4 红线

- **笔记库正文是原文，不做博客化改写**：去第二人称、博客专用排版、编号章节这类润色只在博客侧做，不回灌 notes；但**内容级**纠错与补充必须回灌，不能让两边正文长期不一致。
- **语义型 frontmatter 两端写同一份**（2026-12-07 起）：`title` / `date` / `updated` / `description` / `tags` / `categories` 六项两边保持一致（Obsidian 的属性面板读的就是这份）；`toc` / `mathjax` / `permalink` 等主题开关只留本仓库。**字段顺序固定**为 `title` → `date` → `updated` → `description` → `tags` → `categories` → `toc`（在 `categories` 之后），顺序不同会让 `git diff --no-index` 误报差异。
- **不带分叉动笔**：探测发现两边都有未合并改动时，先融合，再改。
- **图片不许留相对路径**：`assets/...` 必须转成 `/img/<slug>/...` 再上线。
- 不要仅凭文件名相似就认定同源；以内容比对为准。
- 不要把**未在 notes 3.2 表登记**、又没有 frontmatter `title` 的笔记当成博文发布。
- 同一篇文章不要在两个仓库各改一半、最后只提交一边。
- 同步结论（谁改了、怎么合的）要写进 `D:/Workplace/hexo/.workbuddy/memory/` 当日日志。

---

## 二、本仓库其他既有约定

- 改 `_config.fluid.yml` 或文章 front-matter 后，增量 `hexo generate` 不生效（Hexo 只按源文件 hash 判重，不跟踪主题配置）。必须 `rm -f db.json` 后全量生成。
- 自定义 JS/CSS **不需要**手动 bump `?v=N`：`scripts/asset-version.js` 按文件内容 md5 自动注入版本号（主题自带脚本也覆盖）。但新增资源仍要在 `_config.fluid.yml` 的 `custom_js` / `custom_css` 里登记，否则不会加载。
- 分支：`main` 是源码，`gh-pages` 是线上静态站，由 Actions 写入。**不要删 `gh-pages`**，本地也不要建它的跟踪分支。
- 文章原文（尤其日记类）逐字不改；需要逐句换行时用行尾两空格或 `<br>`。
- 部署是否成功，看 `https://raw.githubusercontent.com/zuige66/hexo/gh-pages/...`，不要靠带随机参数的线上 URL 判断（CDN 会命中缓存）。
