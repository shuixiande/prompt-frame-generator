# prompt-frame-generator

根据用户输入的模糊提示词或需求，通过追问补全上下文信息，根据需求类型选择合适的提示词框架，生成结构化的需求框架和优化后的完整提示词。

## 功能介绍

将用户模糊的需求（如"帮我写个文案"、"做个分析"）转化为可直接使用的AI优化提示词。

### 支持的框架

| 需求类型 | 框架 | 说明 |
|---------|------|------|
| 传统任务、构建复杂高质量提示词 | CRISPE | Capacity、Role、Insight、Statement、Personality、Experiment |
| 自媒体、营销文案、社交媒体 | CO-STAR | Context、Objective、Style、Tone、Audience、Response |
| 职场问题、项目规划 | BROKE | Background、Role、Objectives、Key Results、Evolve |
| 复杂逻辑、数学、深度分析 | 思维链(CoT) | 引导分步思考，展示推理过程 |

## 使用方法

当你有模糊的需求时，直接对Claude说：
- "帮我生成一个提示词框架"
- "我想写个文案，帮我梳理一下需求"
- "帮我优化一下提示词"

技能会自动：
1. 分析你的需求类型
2. 追问补全关键信息
3. 选择合适的框架生成优化提示词
4. 输出给你确认

## 示例

**用户输入**：帮我审定一本教材

**追问**：需求类型？审订目标？受众？输出格式？

**生成提示词**：基于BROKE框架生成完整的审订提示词

## 安装

将`prompt-frame-generator`文件夹复制到`~/.claude/skills/`目录下。

## 文件结构

```
prompt-frame-frame-generator/
├── SKILL.md          # 技能定义文件
└── README.md         # 说明文档
```

## License

MIT