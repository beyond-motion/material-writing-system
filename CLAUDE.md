# CLAUDE.md

Guidance for coding/writing agents operating the **Material-Driven Writing System** (资料驱动写作系统).

## Core Philosophy & Entry Point

- **Human-centric**: The user selects materials, directions, and structure; the agent parses materials, asks probing questions, and drafts/polishes.
- **Mandatory entry**: Always read `_系统/核心路由.md` at session start and inspect existing projects via `项目/*/项目信息.md` before taking action.

## Architecture & Agent Ownership

Workflow: `A0 资料解析 → A1 提问生成 → A2 思考扩展 → B 结构规划 → C 迭代优化 → D 最终成稿`

| Agent File (`_系统/`) | Owns (`项目信息.md` fields) | Primary Output |
|---|---|---|
| `资料解析Agent.md` | Creates project, `资料状态`, `资料卡片` | `资料卡片/*.md` |
| `提问生成Agent.md` | _(read-only on project info)_ | Exploration questions |
| `思考扩展Agent.md` | `扩展状态`, `已生成的扩展卡片`, `待转化扩展卡片` | `扩展卡片/*.md` |
| `结构Agent.md` | `输出卡片`, `文章结构分析`, clears `待转化扩展卡片` | `输出卡片/*.md` |
| `写作Agent.md` | Output state & iteration counts | Iterated output cards |
| `成稿Agent.md` | Finalizes project | `最终成稿-[ProjectName].md` |

- **Field ownership lock**: Each Agent may only mutate the `项目信息.md` fields it owns.
- **A2 Dialogue Mode**: Do not load `思考扩展Agent.md` upfront; start interactive questioning directly and load it only when the user asks to summarize or generate cards ("整理" / "总结" / "生成卡片").
- **Progress recovery**: On resume, check `项目信息.md` (`当前正在优化` or `扩展状态.当前轮次 > 0`) and offer continuation from the recorded checkpoint.

## Directory & Path Rules

```
_系统/                  # Read-only system specs (核心路由.md, *Agent.md, 规范/*.md)
项目/[ProjectName]/     # 项目信息.md, 资料/, 资料卡片/, 扩展卡片/, 输出卡片/, 最终成稿-*.md
```

- **File operations** (Read/Write/Edit/mkdir): use repo-relative paths (`项目/...`, `_系统/...`).
- **Obsidian links & Canvas**: use `{WORK_DIR}/项目/...` where `{WORK_DIR}` is the repository directory name (e.g. `material-writing-system`).
- Always verify actual filenames with Glob before writing links or Canvas nodes (preserve exact Chinese punctuation `，？！`).

## Hard Format Standards

- **Material Cards (`资料卡片/`)**: No `#` H1 header; include source backlinks; single-line spacing except before `##` headers and the closing `>` quote block.
- **Expansion Cards (`扩展卡片/`)**: No `#` H1 header; start with `> **思考起点**: ...` and end with `> **回归资料**: ...` + `> **新的疑问**: ...`; same spacing rule.
- **Output Cards (`输出卡片/`)**: No `#` H1 header; start directly with `##`; **no blank lines anywhere**; no closing quote block (tracking stays in `项目信息.md`).
- **Canvas (`内容白板.canvas`)**: Node heights `600px` (20–30L) / `900px` (40–50L) / `1100px` (50L+); connection labels must be contextual questions; **never use Chinese double quotes `""`** — use `「」`.

## Commands

`/结构` (structure) · `/迭代` (iterate) · `/润色` (polish) · `/成稿` (final draft) · `"生成卡片"` · `"列出所有卡片"`

## Validation

No automated test suite; validate prompt/spec changes manually against the reference fixture `项目/测试项目-Transformer解析/`.
