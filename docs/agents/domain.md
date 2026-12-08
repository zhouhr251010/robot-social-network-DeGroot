# Domain Docs

## Before exploring, read these

- 根目录 `GLOSSARY.md`。
- `docs/adr/` 中与当前任务相关的架构决策。

若文档尚不存在，直接继续工作；无需报告缺失或提前创建空文档。`domain-modeling` 技能在术语或决策实际明确后按需创建它们。

## File structure

采用 single-context 布局：

- `GLOSSARY.md`：项目领域术语。
- `docs/adr/`：项目架构决策。

## Use the glossary's vocabulary

工单、设计、假设与测试名称采用词汇表定义的术语。缺少必要概念时，先核对是否符合项目语义，再将真实缺口交给 `domain-modeling`。

## Flag ADR conflicts

方案若与现有 ADR 冲突，明确指出对应 ADR、冲突内容及重新讨论的理由。
