# Wiki Schema

本目录是 `AIAgent-study` 仓库中的独立 wiki 知识库。人类维护 `raw/`、提问与指定分析方向；AI 负责摘要、交叉引用、归档与维护本目录下的页面。

## 三层结构

- `raw/` — 不可变的原始资料（X 长文提取的 Markdown 与配图 `raw/assets/`）。只读，不改写、不重命名、不删除。
- 页面 — 本目录根下的 `README.md`（总目录）、`overview.md`（综合总览）、`log.md`（append-only 日志），以及 `sources/`、`entities/`、`concepts/`、`comparisons/` 下的主题页。
- 本文件 — 约定与工作流，随协作方式共同演进。

## 目录结构

```text
wiki-for-agent-learning/
  README.md            # 内容总目录（GitHub 目录页自动展示）
  AGENTS.md            # 本规范
  overview.md          # 综合总览
  log.md               # 摄入/查询/维护日志（append-only）
  raw/
    <slug>.md
    assets/<slug>/
  sources/<slug>.md
  entities/<slug>.md
  concepts/<slug>.md
  comparisons/<slug>.md
```

## 页面格式

```markdown
---
tags: [concept, topic]
date: 2026-01-01
sources: 2
---

# Page Title

一段定义或摘要。

## Key points
- 要点，引用来源页 [Source Title](../sources/source-slug.md)

## Related
- [Related Page](../concepts/related-page.md)
```

- 一页一个主题；文件名 kebab-case；H1 与主题一致。
- **链接必须使用相对路径的 Markdown 链接**（GitHub 可直接点击跳转），不要使用 `[[wikilink]]` 语法。
- 链接文字用可读标题，不用裸 slug。
- 所有论断尽量引用到 `sources/` 页面或 `raw/` 原文。
- 矛盾就地标注：

```markdown
> [!warning] Contradiction
> [source-a](../sources/source-a.md) 认为 X，而 [newer-source](../sources/newer-source.md) 给出 Y。
```

## README.md（总目录）

按分类组织，一行一个页面：链接 + 一句话摘要；每次摄入后更新。同时维护「原文目录」与「与课程章节的对应」两张表。

## log.md

只追加、按时间倒序/顺序记录均可，但不要改写旧条目：

```markdown
## [2026-01-01] ingest | Source Title
- New: sources/source-title.md
- Updated: concepts/foo.md, README.md

## [2026-01-02] lint | 健康检查
- Fixed: ...
```

## 工作流

### Ingest
1. 完整阅读新原文（先文本，再配图），写入 `raw/<slug>.md` 与 `raw/assets/<slug>/`。
2. 写 `sources/<slug>.md`：3–8 条要点、关键论断、开放问题。
3. 更新 `README.md` 与相关 `concepts/`、`entities/`、`comparisons/` 页面；新页面必须从 `README.md` 和至少一个相关页面链接到。
4. 如与课程章节相关，在原章节末尾「延伸阅读（可参考 wiki 文档）」补链接，并在 wiki 页面补「对应课程章节」。
5. 更新 `overview.md`，并在 `log.md` 追加 ingest 记录。

### Query
先读 `README.md` 定位页面，再综合回答并引用页面名；值得保留的对比/分析可归档为新页面并记入 `log.md`。

### Lint
检查断链、孤立页面、缺失交叉引用、矛盾与过时信息；能安全修复的直接修复，并在 `log.md` 追加 lint 记录。

## Domain notes

- 领域：AI Agent 工程（Agent Harness、Loop、Graph 编排、上下文压缩、Pi 架构、工具设计、评测）。
- 来源：X（Twitter）长文 Article；`raw/<slug>.md` 为原文提取文本，配图在 `raw/assets/<slug>/`。
- 页面语言：中文为主，英文术语保留原文。
- 价格、模型名、版本号等时效性信息必须注明出处与「原文举例」语境，不当作当前事实。
- 不要在本目录生成 `site/` 等构建产物；直接通过 GitHub Markdown 阅读。
