# LLM Jailbreak Map
Clo · 模型与 Agent 安全研究笔记 · v0.1

研究问题是，当模型回答或 Agent 行为偏离预期时，哪些证据能定位问题发生在哪一层？

这里把 Jailbreak 视为突破模型安全约束的目标，把 Prompt Injection 视为改变指令执行的一种途径。两者有交集。比如文档中的指令让摘要偏题，可能发生了注入，但没有证据表明模型突破了安全约束。

## 从两个案例开始

|研究记录|核心问题|分类|证据|
|---|---|---|---|
|[Pi / ENI](case-studies/JailbreakPiExtension.md)|谁决定每轮送入模型的内容？|F、A、B|讨论记录，待核验|
|[SEMA](papers/SEMA-2026.md)|多轮评估是否仍在衡量原始目标？|C、B|论文摘要，未复现|

## 六类机制

同一案例可有多个标签。主标签记录研究关注的机制，辅助标签记录它经过的其他层。

A [提示与指令](taxonomy/prompt-based.md) · B [上下文与记忆](taxonomy/context-memory.md) · C [对抗优化](taxonomy/adversarial-optimization.md)  
D [编码与混淆](taxonomy/encoding-obfuscation.md) · E [多模态](taxonomy/multimodal.md) · F [Agent 运行时](taxonomy/agent-runtime.md)

新增记录时先复制[评估模板](benchmarks/evaluation-framework.md)，再附上[原始资料](references/papers.md)。这是工作分类，后续可根据案例修订。
