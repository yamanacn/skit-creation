---
name: config
description: 配置项目信息（世界观、角色设定、输出路径等）。首次使用 skill 时自动触发，也可手动运行。
collection: screenplay-workflow
tags: [setup, configuration]
---

# 项目配置向导

## 使用方法

```
/config
/config --reset
```

- 无参数：增量配置模式（修改已有配置）
- `--reset`：重置所有配置，重新开始

---

## 执行流程

### 阶段1：检查现有配置

1. 检查项目根目录下的 `config.json` 是否存在
2. 如果存在且无 `--reset` 参数 → 进入增量配置模式
3. 如果不存在或有 `--reset` 参数 → 进入完整配置模式

---

### 阶段2：智能扫描项目文件

使用 Glob 扫描项目中的关键文件：

**世界观文件**：
- 在项目根目录查找：`worldview*.md`、`世界观*.md`、`*世界观*.md`

**角色设定文件**：
- 在项目根目录查找：`character*.md`、`*角色*.md`、`*角色设定*.md`

**作者人格文件**：
- 在 `.kiro/` 目录查找：`author_persona*.md`、`*人格*.md`

**写作风格文件**：
- 在 `.kiro/` 目录查找：`writing_style*.md`、`*风格*.md`

**输出目录**：
- 扫描已存在的目录：`scripts/`、`scenes/`、`actions/`、`vfx/`、`dialogues/`、`visual_guides/`、`prompts/`

将扫描结果整理为选项列表。

---

### 阶段3：交互式配置

使用 AskUserQuestion 逐项询问用户。

#### 配置项分组

**核心配置**（必问）：
1. 世界观设定文件
2. 角色设定文件

**创作规范**（可选）：
3. 作者人格文件
4. 写作风格文件

**输出路径**（可选）：
5. 剧本输出目录（默认 `scripts/`）
6. 场景设计输出目录（默认 `scenes/`）
7. 动作设计输出目录（默认 `actions/`）
8. 特效设计输出目录（默认 `vfx/`）
9. 台词设计输出目录（默认 `dialogues/`）
10. 视觉指导输出目录（默认 `visual_guides/`）
11. 视频提示词输出目录（默认 `prompts/`）

**高级规则**（可选）：
12. 台词长度限制（默认：普通20字，战斗10字）
13. 时长字数对照（默认：2.5分钟=1000字，3分钟=1200字）

#### 问题格式

每个配置项的问题格式：

```
【配置项名称】
当前项目中找到以下文件：
  1. 文件路径1
  2. 文件路径2

选项：
  [1] 使用文件1
  [2] 使用文件2
  [3] 手动输入路径
  [4] 跳过（不配置此项）
  [5] 智能推荐（让我自动选择最合适的）
```

**智能推荐规则**：
- 优先选择文件名最简洁的（如 `worldview.md` > `worldview_v4_资源战.md`）
- 如果有版本号，选择版本号最高的
- 如果有修改时间，选择最近修改的

---

### 阶段4：生成配置文件

根据用户选择，生成 `config.json`：

```json
{
  "version": "1.0",
  "project": {
    "name": "项目名称（从目录名提取）",
    "worldview_file": "worldview_v4_资源战.md",
    "character_file": "十二姬角色设定.md",
    "author_persona": ".kiro/author_persona_乌贼.md",
    "writing_style": ".kiro/writing_style_短剧.md"
  },
  "paths": {
    "characters": "characters/",
    "boss": "characters/BOSS/",
    "scripts": "scripts/",
    "scenes": "scenes/",
    "actions": "actions/",
    "vfx": "vfx/",
    "dialogues": "dialogues/",
    "visual_guides": "visual_guides/",
    "prompts": "prompts/"
  },
  "rules": {
    "max_dialogue_length": 20,
    "max_battle_dialogue_length": 10,
    "duration_to_words": {
      "150": 1000,
      "180": 1200
    }
  },
  "configured_at": "2026-03-12T15:30:00Z",
  "last_updated": "2026-03-12T15:30:00Z"
}
```

使用 Write 工具写入 `config.json`。

---

### 阶段5：验证配置

1. Read `config.json` 确认写入成功
2. 验证配置的文件路径是否存在
3. 输出配置摘要：

```
✅ 配置完成！

【核心配置】
  ✅ 世界观：worldview_v4_资源战.md
  ✅ 角色设定：十二姬角色设定.md
  ✅ 作者人格：.kiro/author_persona_乌贼.md
  ✅ 写作风格：.kiro/writing_style_短剧.md

【输出路径】
  ✅ 剧本：scripts/
  ✅ 场景设计：scenes/
  ✅ 动作设计：actions/
  ✅ 特效设计：vfx/
  ✅ 台词设计：dialogues/
  ✅ 视觉指导：visual_guides/
  ✅ 视频提示词：prompts/

配置已保存到：config.json

现在可以使用 /create、/review、/pipeline 等 skill 开始创作了！
```

---

## 增量配置模式

如果 `config.json` 已存在，进入增量配置模式：

1. Read `config.json` 读取现有配置
2. 展示当前配置状态：

```
当前配置：
  ✅ 世界观：worldview_v4_资源战.md
  ✅ 角色设定：十二姬角色设定.md
  ❌ 作者人格：未配置
  ✅ 写作风格：.kiro/writing_style_短剧.md

请选择要修改的项：
  [1] 世界观设定
  [2] 角色设定
  [3] 作者人格（未配置）
  [4] 写作风格
  [5] 输出路径
  [6] 高级规则
  [7] 查看完整配置
  [8] 重置所有配置
  [9] 完成配置
```

3. 根据用户选择，只修改对应的配置项
4. 更新 `config.json` 的 `last_updated` 字段
5. 输出更新摘要

---

## 错误处理

- **配置文件损坏**：提示用户重置配置
- **配置的文件不存在**：提示用户更新配置或智能降级
- **用户中断配置**：保存已配置的部分，下次继续

---

## 注意事项

1. **不要过度询问**：如果用户选择"跳过"，不要反复提示
2. **智能推荐要准确**：优先级规则要清晰
3. **配置要可回退**：支持查看和修改已有配置
4. **提示要友好**：用 emoji 和清晰的状态标识（✅❌）
