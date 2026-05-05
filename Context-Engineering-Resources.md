* https://medium.com/the-ai-forum/automatic-context-compression-in-llm-agents-why-agents-need-to-forget-and-how-to-help-them-do-it-43bff14c341d                                   
* https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus
* https://grok.com/share/bGVnYWN5LWNvcHk_1c999ae7-4d01-49f0-9e8d-2b0f42412dd6
* https://stevekinney.com/courses/ai-development/claude-code-compaction#:~:text=Compacting%20in%20Claude%20Code%20is,When%20to%20Use%20It

<html>
<body>
<!--StartFragment--><html><head><style type="text/css"><!--br {mso-data-placement:same-cell;}--></style></head><body>
Type | What It Does | Typical Reduction | Risk | Used In
-- | -- | -- | -- | --
Manual Tightening | Remove fluff ("please", "could you", fillers) | 10-30% | Low | All good prompts
Structural | Use headings, lists, labels instead of paragraphs | 20-40% | Low | Claude Code, Cursor
Summarization | LLM summarizes old history into dense summary | 50-80% | Medium (loss of detail) | Auto-compact in agents
Semantic Compression | Remove redundant phrases, keep key entities | 40-60% | Low-Medium | LLMLingua, custom tools
Compaction | Periodic full context reset + dense summary | High | Medium | Claude Code (auto)
Offloading | Move large tool results to files / external memory | Very High | Low (if retrieved) | LangGraph, Deep Agents
Hard/Token-level | ML-based token pruning (LLMLingua, evaluator heads) | 50%+ | Higher | Advanced RAG/agents

</body></html><!--EndFragment-->
</body>
</html>
