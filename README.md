# Screenplay Workflow - 剧本创作工作流

一套完整的剧本创作、审查、制作管线 Skills 集合，适用于任何类型的剧本项目。

## ✨ 特性

- 🎬 **完整的创作管线**：从剧本创作到视频提示词生成
- 🤖 **AI 驱动**：集成 Qwen 和 Claude，自动化创作流程
- 🔧 **高度可配置**：通过 config.json 适配不同项目
- 📊 **质量审查**：内置多维度审查标准
- 🎨 **制作文档生成**：自动生成场景、动作、特效、视觉指导

## 📦 包含的 Skills

### 1. `/config` - 项目配置
配置项目信息（世界观、角色设定、输出路径等）。

**首次使用时必须运行**，也可手动修改配置。

```bash
/config              # 配置或修改项目设置
/config --reset      # 重置所有配置
```

### 2. `/create` - 统一创作入口
创作剧本、角色设定、BOSS设定、战斗场景等任何文本内容。

**模式**：
- 默认模式：Qwen 单独创作
- 比稿模式：Qwen vs Codex 并行创作，Claude 融合最优版

```bash
/create EP03剧本，主角和伙伴 vs 反派
/create --compete EP03剧本
/create 战斗场景，主角 vs BOSS
```

### 3. `/review` - 统一审查入口
审查剧本、设定、战斗场景的质量。

**自动识别内容类型**，应用对应审查标准。

```bash
/review scripts/ep01.md
/review scripts/ep03_draft.md --focus character-voice
/review scripts/ep03_draft.md --focus dialogue --fix
```

### 4. `/polish-dialogue` - 台词优化
诊断并优化剧本中的所有台词。

基于专业台词创作法则。

```bash
/polish-dialogue scripts/ep01.md
```

### 5. `/pipeline` - 制作管线
一键串联完整制作流程。

**流程**：剧本 → 场景设计 → 动作设计 → 特效设计 → 视觉指导 → 视频提示词

```bash
/pipeline scripts/ep01.md
/pipeline scripts/ep01.md --from vfx
```

## 🚀 快速开始

### 1. 安装依赖

确保已安装：
- [Claude Code](https://claude.ai/code)
- [Qwen CLI](https://github.com/QwenLM/Qwen)

### 2. 克隆仓库

```bash
git clone <仓库地址>
cd <项目目录>
```

### 3. 首次配置

运行配置向导：

```bash
/config
```

配置向导会引导你：
- 填写项目名称
- 指定世界观文件
- 指定角色设定文件
- 指定作者人格文件
- 指定写作风格文件
- 配置输出路径

你可以：
- 手动输入文件路径
- 选择智能扫描自动发现
- 跳过某些配置项（后续补充）

### 4. 开始创作

```bash
# 创作剧本
/create EP01剧本，主角 vs 反派

# 审查质量
/review scripts/ep01.md

# 生成制作文档
/pipeline scripts/ep01.md
```

## 📁 项目结构约定

```
project/
├── config.json                 # 项目配置（自动生成）
├── worldview*.md               # 世界观设定
├── *角色*.md                   # 角色设定总览
├── .kiro/
│   ├── author_persona*.md     # 作者人格
│   ├── writing_style*.md      # 写作风格
│   └── skills/                # Skills 目录
├── agents/                     # Agents 目录
├── characters/                 # 角色详细信息
│   ├── {角色名}/
│   │   ├── appearance*.md     # 外观特征
│   │   └── combat*.md         # 战斗描述
│   └── BOSS/
│       └── {BOSS名}/
│           ├── appearance*.md
│           └── abilities*.md
├── scripts/                    # 剧本输出
├── scenes/                     # 场景设计输出
├── actions/                    # 动作设计输出
├── vfx/                        # 特效设计输出
├── dialogues/                  # 台词设计输出
├── visual_guides/              # 视觉指导输出
└── prompts/                    # 视频提示词输出
```

## 🎯 设计理念

### 1. 渐进式配置
- 首次使用有向导，零门槛
- 可以跳过任何配置项
- 支持智能扫描，自动选择最佳匹配
- 按需补充，不强制一次配置完

### 2. 约定优于配置
- 标准目录结构和命名约定
- 智能发现项目文件
- 容错性强，找不到文件自动降级

### 3. 泛化与灵活
- Skills 不硬编码项目特定信息
- 通过 `config.json` 适配不同项目
- 支持中英文文件名
- 支持版本号后缀（如 `worldview_v2.md`）

## 📝 配置文件说明

`config.json` 由 `/config` 自动生成，包含：

```json
{
  "version": "1.0",
  "project": {
    "name": "项目名称",
    "worldview_file": "worldview.md",
    "character_file": "characters.md",
    "author_persona": ".kiro/author_persona.md",
    "writing_style": ".kiro/writing_style.md"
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
  }
}
```

## 🔧 高级用法

### 比稿模式

让 Qwen 和 Codex 同时创作，Claude 融合最优版本：

```bash
/create --compete EP03剧本
```

### 聚焦审查

针对特定维度进行审查：

```bash
/review scripts/ep03.md --focus character-voice
/review scripts/ep03.md --focus dialogue --fix
```

### 从中间步骤开始

跳过已完成的步骤：

```bash
/pipeline scripts/ep01.md --from vfx
```

## 🤝 适用项目类型

这套工作流可以适配：
- 短剧创作
- 长篇剧本
- 游戏剧情
- 动画脚本
- 小说创作

只需按约定组织文件，运行 `/config` 配置即可使用。

## 📄 许可证

MIT License

## 🙏 致谢

感谢所有为这个项目做出贡献的开发者。

---

详细文档见 `.kiro/skills/README.md`
