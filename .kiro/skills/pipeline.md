---
name: pipeline
description: 一键串联制作管线。输入剧本路径，自动执行场景设计→动作设计→特效设计→视觉指导→视频提示词全流程。
collection: screenplay-workflow
tags: [production, pipeline, automation]
---

# 制作管线自动化

## 使用方法

```
/pipeline <剧本文件路径> [--from <步骤名>]
```

示例：
- `/pipeline scripts/ep_ro姬_绝对零度_v4_数据塔_完整版.md`
- `/pipeline scripts/ep01_觉醒.md --from vfx`

`--from` 可选值：`scene` | `action` | `vfx` | `visual` | `prompt`
使用 `--from` 时，跳过的步骤对应的输出文件必须已存在。

---

## 执行流程

### 阶段0：初始化

1. **检查 `config.json` 是否存在**：
   - 如果不存在 → 提示用户运行 `/config` 进行配置
   - 如果存在 → Read `config.json`，加载配置

2. **解析参数**：提取剧本路径和 `--from` 参数

3. **集数识别**：从文件名提取集数标识，规则：
   - `ep01_觉醒.md` → `ep01`
   - `ep02_希望降临.md` → `ep02`
   - `ep_ro姬_绝对零度_v4_数据塔_完整版.md` → `ep_ro姬_绝对零度`（取到第一个 `_v` 之前，若无则取全名去掉扩展名）

4. **确定输出路径**：
   - 场景设计：`${config.paths.scenes}{集数ID}_scene_design.md`
   - 动作设计：`${config.paths.actions}{集数ID}_action_design.md`
   - 特效规格：`${config.paths.vfx}{集数ID}_vfx_spec.md`
   - 视觉指导：`${config.paths.visual_guides}{集数ID}_visual_guide.md`
   - 视频提示词：`${config.paths.prompts}{集数ID}_shots.json`

5. **读取剧本**：Read 剧本文件，确认存在

6. **确定起始步骤**：根据 `--from` 参数决定从哪步开始
   - 若指定了 `--from`，检查上游输出文件是否已存在，不存在则报错终止

输出初始化摘要：集数ID、输出路径列表、起始步骤、跳过步骤。

---

### 阶段1：场景设计 + 动作设计（并行）

**跳过条件**：`--from` 为 `vfx` / `visual` / `prompt`

两个任务互不依赖，使用 `run_in_background: true` 并行执行。

#### 1A：场景设计

组装简化 prompt，让 Qwen 自主读取文件：
```
你是场景设计专家。请先阅读 agents/scene_designer.md 了解你的工作手册和输出规范。

## 任务
为剧本 {剧本路径} 设计完整的场景环境方案。

## 你需要自主读取的文件
- {剧本路径}（剧本内容）
- ${config.project.worldview_file}（世界观设定）
- ${config.project.character_file}（角色能量颜色）
- 相关角色的战斗描述文件（在 ${config.paths.characters} 目录下搜索）

## 输出文件
创建文件：${config.paths.scenes}{集数ID}_scene_design.md

## 质量标准
- 色彩方案必须与角色能量色形成对比
- 战斗场景必须有可交互元素
- 光照变化必须与剧情节奏同步

请自主读取所需文件，按工作手册的输出规范执行，输出到指定路径。
```

调用：`QWEN_SANDBOX=false qwen -y "{prompt}"`（后台执行）

#### 1B：动作设计

组装简化 prompt，让 Qwen 自主读取文件：
```
你是战斗动作设计师。请先阅读 agents/action_choreographer.md 了解你的工作手册和输出规范。

## 任务
为剧本 {剧本路径} 设计详细的战斗动作方案。

## 你需要自主读取的文件
- {剧本路径}（剧本内容）
- ${config.project.character_file}（角色基础信息）
- ${config.paths.characters}*/战斗描述*.md（角色战斗风格）
- ${config.paths.boss}*_v4.md（BOSS能力设定）

## 输出文件
创建文件：${config.paths.actions}{集数ID}_action_design.md

## 质量标准
- 每个动作必须包含四要素（发力、轨迹、特效、冲击）
- 战斗节奏要有张有弛
- 必杀技要有辨识度

请自主读取所需文件，按工作手册的输出规范执行，输出到指定路径。
```

调用：`QWEN_SANDBOX=false qwen -y "{prompt}"`（后台执行）

**并行完成后**：Read 两个输出文件做快速格式检查，确认生成成功。

---

### 阶段2：特效设计

**跳过条件**：`--from` 为 `visual` / `prompt`
**依赖**：剧本 + 场景设计 + 动作设计

组装简化 prompt，让 Qwen 自主读取文件：
```
你是特效设计师。请先阅读 agents/vfx_designer.md 了解你的工作手册和输出规范。

## 任务
为剧本 {剧本路径} 设计完整的特效规格文档。

## 你需要自主读取的文件
- {剧本路径}（剧本内容）
- ${config.paths.scenes}{集数ID}_scene_design.md（场景设计，环境基础）
- ${config.paths.actions}{集数ID}_action_design.md（动作设计，招式列表）
- ${config.project.character_file}（角色能量颜色）
- ${config.paths.characters}*/战斗描述*.md（角色战斗风格）
- ${config.paths.boss}*_v4.md（BOSS能力设定）

## 输出文件
创建文件：${config.paths.vfx}{集数ID}_vfx_spec.md

## 质量标准
- 角色能量颜色必须与设定严格一致
- 特效规格必须精确到可执行（颜色、形态、持续时间、影响范围）
- 环境反应特效要与场景设计中的材质对应

请自主读取所需文件，按工作手册的输出规范执行，输出到指定路径。
```

调用：`QWEN_SANDBOX=false qwen -y "{prompt}"`

完成后 Read 输出文件，检查：
- 角色能量颜色是否与设定一致
- 是否引用了场景设计中的材质
- 是否覆盖了动作设计中的所有招式

---

### 阶段3：视觉指导

**跳过条件**：`--from` 为 `prompt`
**依赖**：剧本 + 场景设计 + 动作设计 + 特效规格

组装简化 prompt，让 Qwen 自主读取文件：
```
你是视觉指导。请先阅读 agents/visual_director.md 了解你的工作手册和输出规范。

## 任务
为剧本 {剧本路径} 设计完整的视觉指导方案，包含分镜头设计、镜头语言、构图和情绪节奏。

## 你需要自主读取的文件
- {剧本路径}（剧本内容）
- ${config.paths.scenes}{集数ID}_scene_design.md（场景设计）
- ${config.paths.actions}{集数ID}_action_design.md（动作设计）
- ${config.paths.vfx}{集数ID}_vfx_spec.md（特效规格）
- ${config.project.character_file}（角色外观描述）

## 输出文件
创建文件：${config.paths.visual_guides}{集数ID}_visual_guide.md

## 质量标准
- 每个镜头都要标注景别、运镜、构图、情绪
- 镜头覆盖必须完整（每个剧情节点都有对应镜头）
- 色彩方案要与场景设计一致

请自主读取所需文件，按工作手册的输出规范执行，输出到指定路径。
```

调用：`QWEN_SANDBOX=false qwen -y "{prompt}"`

完成后 Read 输出文件，检查镜头覆盖是否完整。

---

### 阶段4：视频提示词

**依赖**：所有上游输出
**这是管线最后一步，整合所有文档生成可执行的视频提示词。**

组装简化 prompt，让 Qwen 自主读取文件：
```
你是执行场记。请先阅读 agents/production_assistant.md 了解你的工作手册和输出规范。

## 任务
整合所有设计文档，生成符合 Seedance 2.0 规范的分镜头视频提示词。

## 你需要自主读取的文件
- {剧本路径}（剧本内容）
- ${config.paths.scenes}{集数ID}_scene_design.md（场景设计）
- ${config.paths.actions}{集数ID}_action_design.md（动作设计）
- ${config.paths.vfx}{集数ID}_vfx_spec.md（特效规格）
- ${config.paths.visual_guides}{集数ID}_visual_guide.md（视觉指导）
- ${config.project.character_file}（角色外观描述）

## 输出文件
创建文件：${config.paths.prompts}{集数ID}_shots.json

## 质量标准
- JSON 格式必须合法
- 每个镜头的 prompt 字段要包含场景、人物、动作、光影、特效、情绪的完整描述
- 镜头数量要覆盖完整剧情

请自主读取所需文件，按工作手册的输出规范执行，输出到指定路径。
```

调用：`QWEN_SANDBOX=false qwen -y "{prompt}"`

完成后 Read 输出文件，检查：
- JSON 格式是否合法
- 镜头数量是否覆盖完整剧情
- 每个 prompt 是否包含足够的视觉细节

---

### 阶段5：总结报告

输出管线执行总结：

```
## 管线执行完成

**剧本**：{剧本文件名}
**集数**：{集数ID}

| 步骤 | 输出文件 | 状态 |
|------|----------|------|
| 场景设计 | ${config.paths.scenes}{集数ID}_scene_design.md | ✅/⏭️跳过/❌失败 |
| 动作设计 | ${config.paths.actions}{集数ID}_action_design.md | ✅/⏭️跳过/❌失败 |
| 特效规格 | ${config.paths.vfx}{集数ID}_vfx_spec.md | ✅/⏭️跳过/❌失败 |
| 视觉指导 | ${config.paths.visual_guides}{集数ID}_visual_guide.md | ✅/⏭️跳过/❌失败 |
| 视频提示词 | ${config.paths.prompts}{集数ID}_shots.json | ✅/⏭️跳过/❌失败 |

**审查备注**：{每步审查中发现并修复的问题摘要，无则写"无"}
```

---

## 错误处理

- **Qwen 调用失败**：记录错误，跳过当前步骤，继续后续步骤（后续步骤缺少输入时标注警告）
- **输出格式不合格**：Claude 直接 Edit 修复，不重新调用 Qwen
- **上游文件缺失**（`--from` 模式）：报错并终止，提示用户先完成缺失步骤
- **Qwen 未能自主读取文件**：检查输出文件是否为空或格式错误，Claude 补充必要上下文后重试一次
- **同一步骤最多修复1轮**：超出则标注问题，继续下一步

## 步骤名称映射

| --from 值 | 起始步骤 | 跳过步骤 |
|-----------|----------|----------|
| scene | 阶段1（仅场景） | 无 |
| action | 阶段1（仅动作） | 无 |
| vfx | 阶段2 | 场景+动作 |
| visual | 阶段3 | 场景+动作+特效 |
| prompt | 阶段4 | 场景+动作+特效+视觉 |
