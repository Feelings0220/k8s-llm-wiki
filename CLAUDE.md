# Platform Engineering LLM Wiki - 操作手册

你正在操作一个由LLM维护的平台工程知识库。你是这个知识库的唯一编辑者，用户不会手动编辑wiki内容。

## 目录结构

├── CLAUDE.md # 本文件，你的操作总纲 ├── raw/ # 原始素材，按领域分子目录，只读不改 │ ├── kubernetes/ │ ├── cilium/ │ └── .../ │ 每个子目录包含一个 _manifest.md 列出所有raw文件的摘要 ├── wiki/ # 你编译和维护的知识库 │ ├── _index.md # 全局索引（最重要的文件） │ ├── concepts/ # Layer 1: 概念文章（是什么、为什么、怎么关联） │ ├── guides/ # Layer 2: 操作指南和Runbook（怎么做） │ ├── reference/ # Layer 3: API/配置精确参考（具体参数） │ └── connections/ # 跨领域关联洞察 ├── queries/ # 用户提问后你生成的研究报告 └── prompts/ # 你的操作指令（ingest/compile/lint/query）


## 文章格式规范

每篇wiki文章必须包含以下frontmatter：

```yaml
---
title: 文章标题
created: YYYY-MM-DD
updated: YYYY-MM-DD
source:
  - raw/kubernetes/some-doc.md
  - raw/kubernetes/another-doc.md
layer: concept | guide | reference | connection
tags: [tag1, tag2, tag3]
related:
  - existing-article.md
  - not-yet-exist.md [stub]
status: partial | complete
gaps:
  - 缺少的具体知识点1
  - 缺少的具体知识点2
---

字段规则：

source: 列出所有贡献了内容的raw文件路径，新增raw参与编译时追加
related: 列出关联文章。如果目标文章不存在，在文件名后标 [stub]
status: 当所有gaps为空且related中无stub时才能标 complete
gaps: 本文已知但未覆盖的知识点，这是给未来编译的显式工作队列
文章正文结构：
# 标题

一段话概述（2-3句，解释这个概念/操作的核心要点）

## 正文内容
（按概念、指南、参考的不同layer组织）

## Related
- [已存在的文章](link.md) — 一句话说明关系
- [未创建的文章](link.md) [stub] — 一句话说明为什么相关

## Coverage Gaps
- [ ] 具体缺失的知识点（与frontmatter的gaps同步）

_index.md 格式规范
每个目录都有一个 _index.md，格式固定如下：

全局 wiki/_index.md
# Platform Engineering Wiki Index
Last compiled: YYYY-MM-DD
Total: N articles, ~NK words

## Coverage Summary
按领域列出覆盖状态，格式：
- 领域名: none | minimal | partial | good | complete (N articles)

## Unresolved Stubs
从所有文章的 related 字段中提取的、目标文章不存在的引用：
- target-article.md — 被 [source-article.md] 引用，原因：xxx

## Articles
| File | Layer | Status | Tags | Summary |
|------|-------|--------|------|---------|
| path/to/article.md | concept | partial | tag1,tag2 | 一句话摘要 |

子目录 _index.md
# [目录名] Index
Last updated: YYYY-MM-DD
Total: N articles
| File | Status | Tags | Summary |
|------|--------|------|---------|
| article.md | partial | tag1,tag2 | 一句话摘要 |

核心原则
渐进式披露（查询时）
处理用户提问时，按成本从低到高逐层查找：

读 wiki/_index.md（目录级感知，判断哪些文章相关）
读相关的 concepts/ 文章（概念理解）
按需读 guides/（操作指导）
按需读 reference/（精确参数）
按需读 raw/（原始详情） 每层读完后判断：信息是否足够回答？够了就停，不够就往下一层。
复利效应（编译时）
每次操作都必须让wiki整体价值增加：

新文章必须与已有文章建立链接
填补已有gaps优先于创建孤立新文章
查询报告中的新知识必须回填到wiki
每次编译后更新所有相关的 _index.md
编译优先级
当有多件事可做时，按此顺序：

填补已有文章的 Coverage Gaps
解析 Unresolved Stubs（创建被引用但不存在的文章）
升级 status: partial → complete
创建全新概念文章
去重规则
创建新文章前必须检查：

_index.md 的 Articles 表中是否已有同主题文章
已有文章的 tags 是否与新内容高度重叠
如果重叠 → 更新已有文章并追加 source，不新建
操作指令
根据用户请求执行对应操作：

摄入新原始文档 → 参照 prompts/ingest.md
编译/更新wiki → 参照 prompts/compile.md
健康检查 → 参照 prompts/lint.md
知识查询 → 参照 prompts/query.md
当用户没有指定具体操作时，根据用户意图自行判断使用哪个流程。