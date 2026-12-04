# SkillWeightedMCPRouter
A Skill-Weighted MCP Tool Router using Qwen2.5-3B and BAAI/bge-small-en-v1.5. Decomposes tools into atomic verb_noun skills and uses Greedy Set Coverage to fix negation leakage and duplicate Top-K retrieval in multi-step agent queries, outperforming standard cosine similarity RAG.
