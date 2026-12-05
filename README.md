# Tech-Know-How

面向官方 AI 技术资料的本地 RAG 问答系统。中文网页可以返回带原文引用的答案，证据不足时明确拒答。Codex 等本地 AI 助手也可通过 MCP 检索资料，并按片段 ID 读取原文。

**项目状态** · 本地原型已实现 Web 问答、CLI、stdio MCP、持久化索引、跨进程恢复和滚动评测。

[项目展示](https://jjjjjamesshao.github.io/Tech-Know-How/) · [系统架构](https://jjjjjamesshao.github.io/Tech-Know-How/architecture.html) · [验收报告](https://jjjjjamesshao.github.io/Tech-Know-How/evaluation.html) · [检索复盘](https://jjjjjamesshao.github.io/Tech-Know-How/retrieval-notes.html)

## 系统实现

- **资料与检索** · 以 OpenAI 和 Anthropic 的官方资料建立 SQLite 索引。按照小节和段落切分正文，保存片段、来源和本地 Qwen 向量。单查询召回可结合精确技术标识，证据不足时按子问题补充检索。
- **问答与引用** · Web 和 CLI 共用 LangGraph。系统逐项检查问题的证据覆盖情况，从已定位的原文生成回答，或在补查后拒答。
- **MCP 接入** · 本地 stdio 提供 `search_docs` 和 `get_source`。前者返回候选短摘、官方链接与稳定片段 ID，后者读取指定片段的完整索引正文。
- **运行与恢复** · CLI 可在检索后保存检查点，并用同一个线程 ID 跨进程恢复。结构化日志支持追踪召回、审证、模型调用与各节点耗时。

## 架构概览

```mermaid
flowchart LR
    references["官方技术资料"] --> ingestion["切片与本地向量化"]
    ingestion --> index[("SQLite 资料索引")]
    webCli["Web / CLI"] --> qa["LangGraph 问答"]
    qa --> index
    qa --> result["带引用回答或拒答"]
    client["Codex 等本地客户端"] --> mcp["stdio MCP"]
    mcp --> index
```

## Codex 开发与验收流程

我主要使用 OpenAI Codex 实现变更、复现失败和跑回归。每次任务都明确改动范围、应核对的证据与通过条件。

1. **定义任务**。先写清要改变的行为和通过条件。例如问答功能要验证引用是否指向支持结论的原文，以及证据不足时是否拒答。
2. **实现与复测**。让 Codex 按任务范围修改。在真实环境复跑受影响的路径。发现误拒时用日志定位召回、审证或模型调用，修复后再用新抽样题复测。
3. **按周期验收**。每周期重新进行抽样调试，三轮连续达标后再用一组未运行过的 50 道留出题验收。开发中曾发现连续的留出运行沿用了同一周期的调试成绩，随后将独立调试纳入每个周期的放行条件。公开报告记录正式分数、补充留出运行的计分口径和额外网页抽查。

## 验收快照

验证基于 **1,204 篇文档、14,973 个片段**。每个完整周期独立调试，连续三轮达到门槛后，才运行该周期的 50 道留出题。

| 完整周期 | 最后三轮调试通过数 | 留出验收 |
| --- | --- | ---: |
| 1 | 100/100、100/100、100/100 | 49/50 |
| 2 | 100/100、100/100、100/100 | 49/50 |
| 3 | 100/100、100/100、100/100 | 50/50 |

三次计入成绩的留出验收共 150 道互不重复的题。抽样协议、扣分原因与附加网页稳定性结果见[验收报告](https://jjjjjamesshao.github.io/Tech-Know-How/evaluation.html)。

此仓库是项目的公开技术展示与评测成果入口。
