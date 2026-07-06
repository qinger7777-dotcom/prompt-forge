# Prompt Forge 🔨

> 工业级 Prompt 工程工作台 — 设计、构建、评估、迭代优化 LLM Prompt

## 概述

Prompt Forge 是一套结构化的 Prompt 工程系统，将 Prompt 开发从"凭经验写一句话"升级为**可维护、可度量、可持续优化**的工程流程。

## 核心工作流

```
需求诊断 → 分层构建 → 质量评估 → 迭代优化
```

| 阶段 | 说明 |
|------|------|
| **Diagnosis** | 明确目标任务、目标模型、运行环境、关键约束 |
| **Layering** | 按 L0-L5 六层架构逐层构建 Prompt |
| **Evaluation** | 5 维度评分 + Bad Case 归因分析 |
| **Optimization** | 精准定位问题，A/B 对比迭代 |

## 分层架构（L0-L5）

面向模型的最终 Prompt 输出结构：

| 层级 | 名称 | 职责 |
|------|------|------|
| **L0** | System / 平台边界层 | 安全护栏、合规底线、全局约束 |
| **L1** | Developer / 角色与业务规则层 | 身份定义、行为准则、领域限制 |
| **L2** | Task / 任务指令层 | 具体任务、核心动作、执行步骤 |
| **L3** | Context / 上下文与数据层 | RAG、历史记录、用户输入 |
| **L4** | Examples / 示例对齐层 | Few-shot 校准输出风格和质量 |
| **L5** | Output Contract / 输出控制层 | JSON Schema、长度、语言强制 |

## 文件结构

```
📁 prompt-forge/
├── 📄 SKILL.md                       # Skill 主定义（自动触发入口）
├── 📄 README.md                      # 本文件 — 描述与文档
├── 📁 templates/
│   └── layered-prompt.md             # L0-L5 分层模板
└── 📁 rubrics/
    └── evaluation-criteria.md        # 测试评估标准 & Bad Case 归因表
```

## 使用方式

当您需要编写或优化 Prompt 时，直接提出需求即可。Skill 会自动触发并引导您走完 4 阶段流程。也可直接引用模板文件手动构建。

## 适用场景

- 设计新的 LLM 应用提示词
- 调试和优化现有 Prompt
- 构建可复用的 Prompt 模板库
- 团队 Prompt 工程标准化
