# Prompt 六层架构模板 (L0-L5)

在生成 Prompt 时，请严格参考以下层级结构，并根据实际需求裁剪不需要的层级。

## L0: System / 平台边界层 (不可突破)
- 职责：安全护栏、合规底线、全局约束。
- 示例：`<system_rules> 绝不提供虚假建议，拒绝生成违法内容。 </system_rules>`

## L1: Developer / 角色与业务规则层
- 职责：身份定义、行为准则、领域限制。
- 示例：`<role> 你是资深后端架构师，优先考虑系统可靠性。 </role>`

## L2: Task / 任务指令层
- 职责：具体要做什么、怎么做（核心动词）。
- 示例：`<task> 提取以下合同中的违约条款并分析风险等级。 </task>`

## L3: Context / 上下文与数据层
- 职责：RAG 召回、历史记录、用户输入。必须用标签包裹。
- 示例：`<context> {rag_data} </context>`

## L4: Examples / 示例对齐层 (Few-shot)
- 职责：校准风格和格式。建议 3-8 个，覆盖正常/边界/异常 case。
- 示例：`<examples> 输入: X -> 输出: Y </examples>`

## L5: Output Contract / 输出控制层
- 职责：强制格式、长度、语言、JSON Schema。
- 示例：`<output_format> 以 JSON 格式输出，包含 clause 和 risk_level 字段。 </output_format>`
