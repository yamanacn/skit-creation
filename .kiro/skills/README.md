# Screenplay Workflow - 剧本创作工作流

一套完整的剧本创作、审查、制作管线 Skills 集合。

## 📦 包含的 Skills

### 1. `/config` - 项目配置
配置项目信息（世界观、角色设定、输出路径等）。

**首次使用时自动触发**，也可手动运行。

```bash
/config              # 配置或修改项目设置
/config --reset      # 重置所有配置
```

---

### 2. `/create` - 统一创作入口
创作剧本、角色设定、BOSS设定、战斗场景等任何文本内容。

**模式**：
- 默认模式：Qwen 单独创作
- 比稿模式：Qwen vs Codex 并行创作，Claude 融合最优版

```bash
/create EP03剧本，爱攻姬和红魔姬 vs 逻辑扭曲者
/create --compete EP03剧本
/create 战斗场景，RO姬 vs 零度暴君·诺克斯
```

---

### 3. `/review` - 统一审查入口
审查剧本、设定、战斗场景的质量。

**自动识别内容类型**，应用对应审查标准。

```bash
/review scripts/ep01_觉醒.md
/review scripts/ep03_draft.md --focus character-voice
/review scripts/ep03_draft.md --focus dialogue --fix
```

---

### 4. `/polish-dialogue` - 台词优化
诊断并优化剧本中的所有台词。

基于乌贼台词创作六大法则。

```bash
/polish-dialogue scripts/ep_ro姬_绝对零度_v6.md
```

---

### 5. `/pipeline` - 制作管线
一键串联完整制作流程。

**流程**：剧本 → 场景设计 → 动作设计 → 特效设计 → 视觉指导 → 视频提示词

```bash
/pipeline scripts/ep_ro姬_绝对零度_v7.md
/pipeline scripts/ep01_觉醒.md --from vfx
```

---

## 🚀 快速开始

### 1. 首次使用
运行任何 skill 时会自动触发配置向导：
```bash
/create 我的第一个剧本
```

或手动配置：
```bash
/config
```

### 2. 创作剧本
```bash
/create EP01剧本，天选姬和柒小希 vs 数据吞噬者
```

### 3. 审查质量
```bash
/review scripts/ep01_觉醒.md
```

### 4. 生成制作文档
```bash
/pipeline scripts/ep01_觉醒.md
```

---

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

---

## ⚙️ 配置文件说明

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
    "scripts": "scripts/",
    "scenes": "scenes/",
    ...
  },
  "rules": {
    "max_dialogue_length": 20,
    "max_battle_dialogue_length": 10,
    ...
  }
}
```

---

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

---

## 📝 版本

- **Version**: 1.0
- **Created**: 2026-03-12
- **Collection**: screenplay-workflow

---

## 🤝 贡献

这套 Skills 设计为通用的剧本创作工作流，可以适配不同类型的项目：
- 短剧创作
- 长篇剧本
- 游戏剧情
- 动画脚本
- 小说创作

只需按约定组织文件，运行 `/config` 配置即可使用。
