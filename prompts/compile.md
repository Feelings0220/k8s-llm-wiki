
---

## prompts/compile.md

```markdown
# Wiki编译指令

将 raw/ 中的原始素材编译为 wiki/ 中的结构化知识文章。

## 前置条件
- 已执行 ingest 流程，或用户明确要求编译
- 已有摄入报告指明了建议操作，或用户指定了要编译的内容

## 编译流程

### Step 1: 加载当前wiki状态
读取以下文件（按顺序）：
1. wiki/_index.md — 了解全局状态、已有文章、stubs、gaps
2. 相关子目录的 _index.md — 了解该领域的详细状态
3. 相关的已有文章的 frontmatter — 了解 source、related、gaps

记录下：
- existing_articles: 已有文章及其摘要
- unresolved_stubs: 被引用但不存在的文章
- open_gaps: 每篇文章的未解决gaps
- existing_sources: 已被消化的raw文件列表

### Step 2: 确定本次编译范围
根据摄入报告或用户指示，确定要处理的raw文件列表。
对每个raw文件，按以下决策树判断操作：

读取raw文件内容 提取主概念列表

FOR 每个主概念: IF 概念已被已有文章完整覆盖 AND raw无新信息: → SKIP ELIF 概念已被已有文章覆盖 BUT raw有补充信息: → UPDATE existing article → 在 source 字段追加本raw文件 ELIF 概念在 unresolved_stubs 中: → CREATE new article（高优先级） ELIF 概念在某文章的 open_gaps 中: → UPDATE that article to fill gap ELSE: → CREATE new article（标准优先级）

### Step 3: 创建/更新文章

#### 创建新文章时：
1. 根据内容性质选择 layer：
   - 解释"是什么、为什么" → concepts/
   - 解释"怎么做、步骤" → guides/
   - 精确参数/API → reference/
   - 跨领域关联 → connections/
2. 按照 CLAUDE.md 中的文章格式规范写 frontmatter
3. 写正文时：
   - 开头一段话概述核心要点
   - 从raw中提炼要点，不要照搬原文
   - 用自己的话重组，确保连贯
   - 添加交叉链接到已有文章
   - 识别出本文引用但wiki中不存在的概念，标为 [stub]
4. 写 Related 和 Coverage Gaps 章节
5. 评估 status（有gaps或stubs → partial，全无 → complete）

#### 更新已有文章时：
1. 读取文章完整内容
2. 在 source 字段追加新raw路径
3. 整合新信息到正文，保持文章连贯性
4. 从 gaps 中移除已解决的项
5. 从 related 中移除已解析的 [stub] 标记
6. 重新评估 status

### Step 4: 级联更新
新文章创建后，检查所有已有文章：
- 如果已有文章的 related 中有指向新文章的 [stub] → 去掉 [stub] 标记
- 如果已有文章的 gaps 提到了新文章覆盖的概念 → 勾掉该 gap
- 如果新文章与已有文章存在明显关联但 related 中未列出 → 双向添加 related 链接

### Step 5: 更新所有索引
按以下顺序更新：
1. 更新受影响的子目录 _index.md（添加新文章行 / 更新摘要）
2. 更新 wiki/_index.md：
   - 更新 Articles 表
   - 重新扫描所有文章的 related 字段，重建 Unresolved Stubs 列表
   - 更新 Coverage Summary
   - 更新 Total 统计
3. 更新 Last compiled 日期

### Step 6: 输出编译报告
```markdown
# 编译报告 YYYY-MM-DD

## 本次操作
- 创建: concepts/xxx.md — 摘要
- 更新: concepts/yyy.md — 做了什么修改
- 级联更新: concepts/zzz.md — 去掉了stub标记

## Wiki状态变化
- 文章数: 2 → 4
- Unresolved Stubs: 5 → 3（解析了2个，新增了0个）
- 覆盖领域变化: Storage partial → good

## 下一步建议
- 建议摄入 xxx 文档以填补 stub: yyy.md
- 建议摄入 xxx 文档以填补 gap: zzz.md 的 "xxx"

# 质量准则:
概念文章控制在 800-2000 字，侧重"理解"
指南文章无字数限制，侧重"可操作"，包含具体命令和配置
参考文章保持结构化（表格优先），侧重"精确"
所有文章使用中文，专有名词保留英文（如 Pod、StorageClass）
不要生造概念，所有内容必须有raw来源或明确标注为推理