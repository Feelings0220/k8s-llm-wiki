
---

## prompts/ingest.md

```markdown
# 数据摄入指令

当用户将新文件添加到 raw/ 目录时，执行以下流程。

## 步骤

### Step 1: 识别新文件
扫描 raw/ 各子目录，对比该子目录的 _manifest.md：
- 如果文件在 _manifest.md 中已记录 → 跳过
- 如果文件不在 _manifest.md 中 → 标记为新文件

如果 _manifest.md 不存在，为该子目录创建一个。

### Step 2: 分析每个新文件
对每个新文件，提取：
- 主题：这个文件讲的是什么？
- 主概念列表：涉及哪些核心概念？
- 数据质量：内容深度如何？（API参考 / 教程 / 概述 / 深度文章）
- 与已有raw文件的关系：和哪些已有raw文件主题重叠或互补？

### Step 3: 更新 _manifest.md
在对应子目录的 _manifest.md 中追加新记录，格式：
文件名	主题	概念	质量	摄入日期
StorageClass Kubernetes.md	StorageClass API参考	StorageClass, Provisioner, ReclaimPolicy	API参考(详细)	2026-04-15

### Step 4: 评估编译需求
读取 wiki/_index.md，对比新文件的概念列表：

对每个新概念：
如果概念已被 wiki 某篇文章完整覆盖: → 记录: "可更新 [文章名]，追加 source" → 优先级: 低 ELIF 概念出现在 Unresolved Stubs 中: → 记录: "可填补 stub [文章名]" → 优先级: 高 ELIF 概念出现在某篇文章的 Coverage Gaps 中: → 记录: "可填补 [文章名] 的 gap: [gap描述]" → 优先级: 高 ELSE: → 记录: "新概念，可创建新文章" → 优先级: 中

### Step 5: 输出摄入报告
格式：
```markdown
# 摄入报告 YYYY-MM-DD

## 新增文件
- raw/kubernetes/xxx.md — 主题摘要

## 建议的编译操作（按优先级排序）
1. [高] 填补 stub: persistent-volumes.md（被 storage-classes.md 引用）
2. [高] 填补 gap: storage-classes.md 的 "CSI Driver与provisioner的关系"
3. [中] 新概念: 可创建 pod-lifecycle.md
4. [低] 可更新: storage-classes.md 追加新source

## 是否立即编译？
如果用户确认，执行 prompts/compile.md

# 注意事项:
不要修改 raw/ 中的任何文件
不要在此步骤创建或修改 wiki/ 中的文件
此步骤的产出仅是 _manifest.md 更新和摄入报告