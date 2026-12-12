# AI Projects

16 weeks of AI engineering through hands-on projects, Dec 7, 2026 to Mar 26, 2027 (2 hours a day, Mon to Fri). Each week ends with a working project, with a README that explains the design, the results and what I learned.

**Status:** Week 1 in progress · Started Dec 2026

## Roadmap at a glance

![16-week roadmap](roadmap_transparent.png)

The plan has two stages. **Stage 1 (Weeks 1-8)** builds the fundamentals: transformers, prompting, APIs, RAG, evals and agents, ending in a deployed RAG-plus-agent app. **Stage 2 (Weeks 9-16)** goes deeper: fine-tuning, advanced retrieval, MCP and multi-agent systems, memory, observability, security and deployment, ending in a production-grade capstone.

| Phase | Weeks | Focus |
|---|---|---|
| 1. Foundations | 1-3 | Transformers, prompting and sampling, backend basics |
| 2. Retrieval and Evals | 4-6 | Semantic search, RAG with citations, eval harness |
| 3. Agents | 7-8 | ReAct agent from scratch, RAG plus agent app |
| 4. Model and Retrieval Tuning | 9-10 | LoRA fine-tuning, hybrid search and reranking |
| 5. Advanced Agents | 11-13 | MCP and LangGraph, memory, observability and CI evals |
| 6. Security, Production and Capstone | 14-16 | Red-teaming, deployment, final project |

## The 16 weeks

| Week | Project | What I build | Deliverable |
|---|---|---|---|
| 1 | [Attention from scratch](attention-from-scratch) | Byte-level BPE tokenizer, multi-head self-attention in NumPy and PyTorch, attention heatmaps | README explains every tensor shape; output matches `F.scaled_dot_product_attention` |
| 2 | Prompting and sampling lab | Harness that runs prompts N times across temperature and top-p, a 20-question test set comparing zero-shot, few-shot, CoT and a system-prompt variant, a toy KV cache on my Week 1 attention | Repo with harness, `results.csv` and a one-page findings note |
| 3 | Structured extraction API | FastAPI service with `/extract` and `/stream`, Pydantic validation, retries with backoff, SSE streaming | At least 90% schema-valid on 20 sample inputs; retry demo |
| 4 | Semantic paper search | Ingest about 30 papers: chunk, embed, store (Chroma or FAISS); search CLI; chunk sizes 200, 500, 1000 | CLI or API and a chunk-size comparison table; hit/miss on 15 queries |
| 5 | Paper Q&A bot with citations | Retrieval plus generation with citations, metadata filters (year, author), FastAPI `/ask` | Every answer cites chunk IDs; 5 failures labelled retrieval or generation |
| 6 | Eval harness | 30-question golden set, Recall@5, MRR, nDCG, LLM-as-judge for faithfulness and relevance | Error-analysis report with top 3 failure categories and fixes |
| 7 | ReAct agent from scratch | Agent loop with 3 tools (paper search, calculator, file reader), planning, reflection, max-steps stop | Solves at least 7 of 10 tasks; logged traces and failure modes |
| 8 | PaperAssistant v1 | RAG wrapped as a `search_papers` tool, conversation state, approval gate for `save_note` | Live URL on Render, repo, eval report; 70% or higher faithfulness |
| 9 | LoRA fine-tune | 300-500 example instruction dataset, LoRA fine-tune of a 0.5-1B open model on Colab | Notebook, dataset, comparison against a few-shot baseline on 30 held-out items |
| 10 | Retrieval upgrade | BM25 plus vector hybrid with rank fusion, reranker, query rewriting, HyDE | Ablation table of Recall@5, MRR and nDCG across 4 configs |
| 11 | MCP server and LangGraph assistant | MCP server exposing `search_papers` and `save_note`; planner, researcher and writer nodes; checkpoints and human approval | Run resumes from a checkpoint after a forced crash |
| 12 | Memory and compaction | Long-term memory (vector plus key-value), context compaction under a token budget | Recalls a session 1 preference in session 3; about 30% fewer tokens per request |
| 13 | Observability and CI eval gate | Tracing (Langfuse or OpenTelemetry), trajectory evals, tool-call accuracy, GitHub Actions eval gate | CI fails on a deliberately broken prompt; P95 latency and cost per request |
| 14 | Red-team and harden | Suite of 15+ attacks including a poisoned PDF; input and output guardrails, PII redaction, least-privilege tools | Attack success rate before vs after |
| 15 | Production deployment | Redis semantic cache, model router with fallback, Docker Compose (API, Redis, vector DB), load test | Load-test numbers before and after caching; one-page system design doc |
| 16 | Capstone: PaperAssistant v2 | Hybrid RAG, MCP tools, memory, guardrails, tracing and the CI eval gate in one deployed system | Live deployment, repo, eval and security reports, design doc, demo video |

Weeks 4, 5, 6, 8, 10, 12, 13 and 14 extend one shared codebase, the **PaperAssistant** (it answers questions over research papers), so they live together in `paper-assistant/`. The other projects are standalone.

## How each week works

```mermaid
flowchart LR
    L["Learn<br/>videos and papers"] --> B["Build<br/>notebook, then clean code"]
    B --> T["Test<br/>shape tests, evals, comparison to a reference"]
    T --> D["Document<br/>README with results and lessons"]
    D --> P["Push<br/>commit to this repo"]
    P --> R["Review<br/>self-check questions answered on paper"]
    R -->|"gaps found"| B
    R -->|"all checks pass"| N["Next week"]
```

The daily rhythm is: Day 1 learn, Day 2 read and guided practice, Day 3 build, Day 4 build and test, Day 5 finish, write up and self-check.

## Repository layout

```
AI-Projects/
├── README.md
├── LICENSE
├── roadmap_transparent.png
├── attention-from-scratch/      # Week 1
│   ├── README.md
│   ├── week1_attention_from_scratch.ipynb
│   └── attention_heatmap.png
├── prompting-sampling-lab/      # Week 2
├── structured-extraction-api/   # Week 3
├── paper-assistant/             # Weeks 4, 5, 6, 8, 10, 12, 13, 14 (one section per week)
├── react-agent/                 # Week 7
├── lora-finetune/               # Week 9
├── mcp-langgraph-assistant/     # Week 11
├── production-deployment/       # Week 15
└── capstone/                    # Week 16
```

Every project folder has its own `README.md` with the same sections: goal, how it works, tensor shapes or architecture, how to run it, results, and what I learned.

## Tools

Python · NumPy · PyTorch · Hugging Face · FastAPI · Pydantic · Chroma or FAISS · LangGraph · MCP · Langfuse · Docker · Redis · GitHub Actions · Jupyter / Colab · Git and GitHub · a free LLM API (for example Groq)

## License

Apache-2.0
