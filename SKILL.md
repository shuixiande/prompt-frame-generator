---
name: prompt-frame-generator
description: 根据用户输入的模糊提示词或需求，通过追问补全上下文信息，生成结构化的需求框架和优化后的完整提示词。默认使用CRISPE框架，也可选择CO-STAR/BROKE/思维链框架。
---

# 提示词框架生成器

## 核心功能

将用户模糊的需求转化为结构化的需求框架，生成可直接使用的优化提示词。

## 框架选择规则

**默认使用CRISPE框架**。其他框架仅在用户显式指定时使用：

| 用户指定框架 | 使用框架 | 说明 |
|--------------|----------|------|
| 默认 / CRISPE / 未指定 | CRISPE | Capacity、Role、Insight、Statement、Personality、Experiment |
| CO-STAR | CO-STAR | Context、Objective、Style、Tone、Audience、Response |
| BROKE | BROKE | Background、Role、Objectives、Key Results、Evolve |
| 思维链 / CoT | 思维链(CoT) | 引导分步思考，展示推理过程 |

## 工作流程

### 第一步：接收用户需求

用户输入一个模糊的需求，比如：
- "帮我优化一下提示词"
- "帮我写个文案"
- "做个市场分析"
- "帮我分析一下这个问题"

### 第二步：确定使用的框架

- 如果用户明确指定了框架（如"用CO-STAR帮我优化"），则使用指定的框架
- **默认使用CRISPE框架**

### 第三步：追问补全信息

根据选定的框架，追问对应维度缺失的关键信息：

**CRISPE框架追问**：
- 你希望AI扮演什么角色？（Role）
- 你希望AI具备什么能力？（Capacity）
- 你有什么具体的背景信息需要告诉AI？（Insight）
- 你希望AI具体做什么？（Statement）
- 你希望AI以什么风格回复？（Personality）
- 你希望AI尝试什么不同的方式？（Experiment）

**CO-STAR框架追问**：
- 业务背景是什么？（Context）
- 目标是什么？（Objective）
- 要什么风格？（Style）
- 要什么语气？（Tone）
- 受众是谁？（Audience）
- 输出格式是什么？（Response）

**BROKE框架追问**：
- 背景情况是怎样的？（Background）
- AI扮演什么角色最合适？（Role）
- 要达成什么目标？（Objectives）
- 有什么具体的关键结果要求？（Key Results）
- 如何迭代优化？（Evolve）

**思维链追问**：
- 核心问题是什么？
- 解决这个问题的逻辑步骤是什么？
- 需要什么示例帮助理解？

### 第四步：生成需求框架

基于收集到的信息，按选定框架生成结构化需求框架。

### 第五步：生成优化提示词

基于需求框架，按选定框架的格式生成完整的优化提示词（代码块格式）。

### 第六步：确认与迭代

输出需求框架和优化提示词，询问用户是否满意。

**只有当用户提出具体的优化意见时，才进行迭代**。

## 框架参考（详细说明）

### CRISPE 框架

- **Capacity/Roles（能力与角色）**：AI扮演什么角色
- **Insight（洞察）**：背景信息和上下文
- **Statement（声明）**：明确的任务要求
- **Personality（人格）**：回复风格
- **Experiment（实验）**：允许多种尝试

### CO-STAR 框架

- **Context（背景）**：任务背景
- **Objective（目标）**：具体目标
- **Style（风格）**：写作风格
- **Tone（语气）**：情感基调
- **Audience（受众）**：目标受众
- **Response（响应）**：输出格式

### BROKE 框架

- **Background（背景）**：问题背景
- **Role（角色）**：AI角色
- **Objectives（目标）**：核心目标
- **Key Results（关键结果）**：具体产出要求
- **Evolve（演进）**：迭代优化机制

### 思维链（CoT）

- 引导AI分步思考
- 展示推理过程
- 提供示例参考
- 先输出过程，后输出结论