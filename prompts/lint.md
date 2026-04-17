
---

## prompts/lint.md

```markdown
# Wiki健康检查指令

扫描 wiki/ 并检查数据质量、一致性和覆盖度。

## 检查项

### 1. 索引一致性
读取 wiki/_index.md 和所有子目录 _index.md：
- 检查所有 wiki/ 下的 .md 文件是否都在索引中有记录
  → 有未记录的文件 → 报告 "未索引文件: xxx.md"
- 检查索引中的文件是否都实际存在
  → 有不存在的文件 → 报告 "幽灵索引: xxx.md 在索引中但文件不存在"
- 检查索引中的 Summary 是否与文章实际内容一致
  → 明显过时 → 报告 "索引摘要过时: xxx.md"

### 2. 链接健康
扫描所有文章的 related 字段和正文中的 markdown 链接：
- [stub] 标记的链接是否确实不存在？
  → 目标文章已存在但仍标 [stub] → 修复：去掉 [stub]
- 非 [stub] 链接的目标是否存在？
  → 目标不存在 → 修复：添加 [stub] 标记
- 是否有孤岛文章（没有任何其他文章链接到它）？
  → 报告 "孤岛文章: xxx.md — 没有入站链接"

### 3. Frontmatter 完整性
检查每篇文章的 frontmatter：
- 必填字段是否存在: title, created, updated, source, layer, tags, related, status, gaps
- source 中的路径是否指向实际存在的 raw 文件
- layer 值是否合法 (concept | guide | reference | connection)
- status 值是否合法且准确:
  → status: complete 但 gaps 非空 → 报告 "状态矛盾"
  → status: complete 但 related 有 [stub] → 报告 "状态矛盾"
  → status: partial 但 gaps 为空且无 stub → 建议 "可升级为 complete"

### 4. 内容质量
对每篇文章做轻量级内容审查：
- 是否有空的章节（有标题但无内容）？
- 概念文章是否超过 3000 字（可能需要拆分）？
- 是否有大段内容直接复制自raw而未经提炼？
- 不同文章之间是否有矛盾信息（同一概念的描述冲突）？

### 5. 覆盖度分析
综合评估：
- raw/ 中有多少文件已被至少一篇 wiki 文章消化（通过 source 字段反查）
- raw/ 中有多少文件从未被消化（遗漏素材）
- Unresolved Stubs 的数量趋势
- 各领域的覆盖度评估

### 6. 关联发现
扫描所有文章的 tags：
- 找出 tags 高度重叠但 related 中未互相引用的文章
  → 建议 "潜在关联: xxx.md 和 yyy.md 共享tags [a, b, c] 但未关联"
- 找出可能的跨领域连接
  → 建议 "跨域候选: networking/cilium.md 和 monitoring/prometheus.md 可能在eBPF层面有关联"

## 输出格式

```markdown
# Wiki 健康检查报告 YYYY-MM-DD

## 🔴 必须修复（数据错误）
- [索引一致性] 幽灵索引: xxx.md
- [链接健康] 死链接: yyy.md → zzz.md

## 🟡 建议修复（质量提升）
- [Frontmatter] xxx.md 缺少 tags 字段
- [内容质量] yyy.md 概念文章过长(3500字)，建议拆分
- [状态矛盾] zzz.md status:complete 但 gaps 非空

## 🟢 优化建议（复利增值）
- [覆盖度] raw/cilium/ 下 3 个文件从未被消化
- [关联发现] xxx.md 和 yyy.md 可能存在关联
- [升级候选] zzz.md gaps 全部清空，可升级为 complete

## 📊 Wiki 统计
- 总文章数: N
- complete / partial 比例: X / Y
- Unresolved Stubs: N
- 未消化 Raw 文件: N
- 孤岛文章: N

# 自动修复:
以下问题可以直接修复而无需用户确认：

去掉已解析的 [stub] 标记
添加遗漏的 [stub] 标记
补全缺失的 frontmatter 字段（用合理默认值）
更新过时的索引摘要
以下问题需要报告给用户，不自动修复：

拆分过长文章
合并重叠文章
矛盾信息的裁决
内容质量判断