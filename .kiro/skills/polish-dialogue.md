---
name: polish-dialogue
description: 台词优化入口。输入剧本路径，调用台词设计师诊断并优化全部台词。
collection: screenplay-workflow
tags: [dialogue, polish, writing]
---

# 台词优化

## 使用方法

```
/polish-dialogue <剧本文件路径>
```

示例：
- `/polish-dialogue scripts/ep_ro姬_绝对零度_v6_动能吸收版.md`
- `/polish-dialogue scripts/ep01_觉醒.md`

---

## 执行流程

### 阶段0：初始化

1. **检查 `config.json` 是否存在**：
   - 如果不存在 → 提示用户运行 `/config` 进行配置
   - 如果存在 → Read `config.json`，加载配置

2. **解析参数**：提取剧本路径

3. **集数识别**：从文件名提取集数标识，规则：
   - `ep01_觉醒.md` → `ep01`
   - `ep_ro姬_绝对零度_v6_动能吸收版.md` → `ep_ro姬_绝对零度`（取到第一个 `_v` 之前）

4. **确定输出路径**：`${config.paths.dialogues}{集数ID}_dialogue_design.md`

5. **读取剧本**：Read 剧本文件，确认存在

---

### 阶段1：调用台词设计师

组装 prompt，让 Qwen 自主读取文件：

```
你是台词设计师。请先阅读 agents/dialogue_designer.md 了解你的工作手册、创作法则和输出规范。

## 任务
为剧本 {剧本路径} 进行完整的台词诊断和优化设计。

## 你需要自主读取的文件
- {剧本路径}（剧本内容）
- agents/dialogue_designer.md（工作手册）
- ${config.project.character_file}（角色基础信息）
- ${config.project.author_persona}（作者人格和创作标准）
- ${config.project.worldview_file}（世界观设定）
- ${config.paths.boss} 目录下相关BOSS设定文件

## 输出文件
创建文件：${config.paths.dialogues}{集数ID}_dialogue_design.md

## 质量标准
- 每句优化台词必须附带设计说明（功能 + 潜台词 + 人设锚点）
- 必须实现千人千声：不同角色的台词风格有清晰区分
- BOSS 必须有独立人格，拒绝模板化反派台词
- 禁止解说式台词、注水闲聊、同质化表达
- 战斗场景台词节奏紧凑，每句不超过12字

请自主读取所需文件，按工作手册的输出规范执行，输出到指定路径。
```

调用：`QWEN_SANDBOX=false qwen -y "{prompt}"`

---

### 阶段2：审查输出

Read 输出文件 `${config.paths.dialogues}{集数ID}_dialogue_design.md`，检查：

**台词审查清单：**
1. **千人千声** — 不同角色的台词是否有清晰的风格差异
2. **功能性** — 每句台词是否至少承载2项创作功能
3. **潜台词** — 关键台词是否有言外之意
4. **人设一致** — 台词是否符合角色声线表
5. **节奏适配** — 战斗台词是否紧凑，情感台词是否克制
6. **BOSS人格** — BOSS台词是否有独立人格，拒绝模板化
7. **禁忌检查** — 是否触碰了七条禁忌红线

**审查不通过**：Claude 直接 Edit 修复，不重新调用 Qwen。

---

### 阶段3：输出总结

输出审查结果摘要：

```
## 台词优化完成

**剧本**：{剧本文件名}
**输出**：${config.paths.dialogues}{集数ID}_dialogue_design.md

**优化统计**：
| 角色 | 原台词数 | 优化数 | 新增数 | 删除数 |
|------|----------|--------|--------|--------|

**核心改动**：
- [改动1]
- [改动2]

**审查备注**：{审查中发现并修复的问题，无则写"无"}
```

---

## 错误处理

- **Qwen 调用失败**：记录错误，Claude 自行完成台词诊断和优化
- **输出格式不合格**：Claude 直接 Edit 修复
- **同一任务最多修复1轮**：超出则标注问题，输出当前版本
