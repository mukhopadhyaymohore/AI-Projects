# AI Projects

16 weeks of AI learning through hands-on projects. Each week ends with a working project in its own folder, with its own README that explains the design, the results and what I learned.

**Status:** Week 1 in progress · Started Dec 2026

## Roadmap at a glance

![16-week roadmap](roadmap_transparent.png)

## The 16 weeks

| Week | Project | What I build | Deliverable |
|---|---|---|---|
| 1 | [Attention from scratch](attention-from-scratch) | Byte-level BPE tokenizer, multi-head self-attention in NumPy and PyTorch, attention heatmaps | Repo whose README explains every tensor shape; output matches `F.scaled_dot_product_attention` |
| 2 | Mini GPT | Decoder-only transformer with embeddings, MLP blocks, layer norm and a training loop on a small text corpus | Trained model that generates text, loss curves |
| 3 | Fine-tuning with LoRA | Fine-tune a small pretrained model on a custom dataset using Hugging Face and LoRA | Before/after comparison on a held-out set |
| 4 | LLM API app with tools | Chat app using an LLM API, structured outputs and function calling | Working CLI or web app with 2-3 tools |
| 5 | Embeddings and semantic search | Embed a document set, build a vector index, compare retrieval methods | Search demo with a retrieval quality table |
| 6 | RAG pipeline | Chunking, retrieval, reranking and answers with citations over my own documents | Q&A system that cites its sources |
| 7 | Evaluation harness | Test set, automatic metrics and LLM-as-judge scoring for the Week 6 system | Eval report that shows which changes helped |
| 8 | Agent from scratch | ReAct-style loop (reason, act, observe) with a tool registry, no agent framework | Agent that solves multi-step tasks |
| 9 | Agent memory and tools | Short and long-term memory, planning, and tools exposed over MCP | Agent that remembers across sessions |
| 10 | Multi-agent system | Orchestrator and worker agents with clear roles and message passing | Multi-agent demo with logged traces |
| 11 | Research agent with evals | Multi-agent research assistant with an automated evaluation suite | Benchmarked agent and failure analysis |
| 12 | Red-teaming and guardrails | Prompt-injection and jailbreak tests, input/output guardrails | Attack suite and measured defence results |
| 13 | Interpretability and alignment evals | Probing and attention analysis (builds on Week 1), simple alignment and honesty evals | Notebook with findings and limitations |
| 14 | Serving and deployment | FastAPI service, Docker, caching, latency and cost measurements | Deployed endpoint with a load test |
| 15 | Observability and hardening | Tracing, logging, monitoring, rate limits, error handling | Dashboard and incident write-up |
| 16 | Capstone | Combine the best pieces into one end-to-end system | Public repo, demo, and write-up |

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

## Repository layout

```
AI-Projects/
├── README.md
├── LICENSE
├── attention-from-scratch/      # Week 1
│   ├── README.md
│   ├── week1_attention_from_scratch.ipynb
│   └── attention_heatmap.png
├── mini-gpt/                    # Week 2
└── ...
```

Every project folder has its own `README.md` with the same sections: goal, how it works, tensor shapes or architecture, how to run it, results, and what I learned.

## Tools

Python · NumPy · PyTorch · Hugging Face · Jupyter / Kaggle / Colab · Git and GitHub

## License

Apache-2.0
