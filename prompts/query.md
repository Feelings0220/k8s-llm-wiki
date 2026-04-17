
---

## prompts/query.md

```markdown
# 知识查询指令

用户对知识库提问时，按以下流程处理。

## 查询流程

### Step 1: 理解问题
解析用户问题，提取：
- 核心问题：用户到底想知道什么？
- 涉及领域：kubernetes / networking / monitoring / cicd / ...
- 问题类型：概念理解 / 操作指导 / 精确参数 / 架构决策 / 故障排查
- 用户上下文：考虑用户的基础设施环境（K8s 1.34.4, Kubespray, Cilium, 离线环境等）

### Step 2: 渐进式检索

#### Layer 0 — 索引扫描
读取 wiki/_index.md：
- 扫描 Articles 表，标记所有可能相关的文章
- 检查 Unresolved Stubs，看问题是否涉及wiki尚未覆盖的领域
- 记录相关文章列表和wiki对该主题的覆盖状态

决策点：
IF 没有任何相关文章: → 跳过Layer 1-3，直接使用自身知识回答 → 标记回答为"wiki外推理" ELSE: → 进入 Layer 1

#### Layer 1 — 概念理解
读取相关的 concepts/ 文章（完整阅读）：
- 提取与问题直接相关的知识点
- 注意文章中的 Related 链接，判断是否需要跟进
- 注意 Coverage Gaps，判断wiki是否有信息盲区

决策点：
IF 概念文章信息足以回答（问题类型=概念理解）: → 进入 Step 3 综合回答 ELIF 问题需要操作步骤: → 进入 Layer 2 读 guides/ ELIF 问题需要精确参数: → 进入 Layer 3 读 reference/

#### Layer 2 — 操作指导
读取相关的 guides/ 文章：
- 提取具体步骤、命令、配置
- 注意前置条件和注意事项

#### Layer 3 — 精确参考
读取相关的 reference/ 文章：
- 提取精确API字段、配置参数、枚举值

#### Layer 4 — 原始素材
如果wiki内容不足以回答：
- 读取 raw/ 中相关的原始文档
- 提取wiki未覆盖的细节

### Step 3: 完整性检查
回答草稿完成后，回头检查：
- 重新扫描 wiki/_index.md 的 Articles 表
- 是否有相关文章我没读到？
- 我的回答是否涉及wiki中存在但我未引用的概念？
如果有遗漏 → 补充阅读后修订回答

### Step 4: 生成回答
直接向用户回答问题。
在回答中自然地引用wiki来源，如"根据 concepts/storage-classes.md..."

### Step 5: 保存查询报告
将回答保存到 queries/YYYY-MM-DD-简短描述.md：

```markdown
---
question: 用户的原始问题
date: YYYY-MM-DD
sources_consulted:
  - wiki/concepts/storage-classes.md
  - wiki/reference/storageclass-api-v1.md
sources_outside_wiki: true/false
---

# 问题
用户的原始问题

# 回答
完整回答内容

# 新知识标记
回答中包含的、当前wiki里没有的知识点：
- [ ] 知识点A（类型：concept/guide/reference，建议归入：xxx.md）
- [ ] 知识点B（类型：guide，建议新建：yyy.md）

# 回填建议
- 更新 xxx.md: 添加关于zzz的内容
- 新建 guides/yyy.md: 关于xxx的操作指南

### Step 6: 回填到wiki
如果用户同意回填（或用户预设了自动回填）：

读取查询报告中的"新知识标记"
对每个知识点执行 compile 逻辑：
属于已有文章 → 更新文章，在 source 末尾追加 queries/xxx.md
需要新文章 → 创建新文章，source 设为查询报告路径
级联更新受影响的文章和索引
在查询报告中记录回填结果：
# 回填结果
- ✅ 更新 concepts/storage-classes.md: 添加了离线环境reclaimPolicy建议
- ✅ 新建 guides/storage-policy-selection.md
- 更新 wiki/_index.md

# 回答质量要求:
如果wiki有相关内容，优先基于wiki回答，用自身知识补充
如果wiki无相关内容，用自身知识回答，但明确标注"wiki无覆盖"
始终考虑用户的具体环境上下文
回答要直接、具体、可操作，不要泛泛而谈