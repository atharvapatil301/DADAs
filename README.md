# DADAs: Deployable Agentic Design Architectures

*Not to be confused with the other DADA, Defence Against the Dark Arts, the Hogwarts post so cursed that no professor lasts more than a year. These agents have to survive something scarier: hidden tests.* 🧙

LLM agent systems, each built on a different agent architecture, each deployed as a live web app, and each measured against a baseline rather than demoed on a happy path.



| | Project | Architecture | What it shows |
|---|---|---|---|
| **DADA1** | [Trip Planner Agent](https://github.com/atharvapatil301/Trip-Planner-Agent) · [live demo](https://trip-planner-agent-ris7.onrender.com/) | Single tool-using agent with conversation memory | A trip planner that refuses to invent prices, opening hours or forecasts its APIs never returned. |
| **DADA2** | [SEC Filings Agent](https://github.com/atharvapatil301/SEC-Filings-Agent) · [live demo](https://sec-filings-agent-swmy.onrender.com/) | Agentic RAG graph with a decision-model router and diagnosis | A RAG agent that picks a retrieval strategy per question type, answering with about half the model calls and under a third of the time of a fixed escalation ladder. |
| **DADA3** | [Bug-Fixing Agent Team](https://github.com/atharvapatil301/Bug-Fixing-Team) · [live demo](https://bug-fixing-team-udfx.onrender.com/) | Multi-agent team: triage, parallel fixer–verifier pairs, sandboxed verification | A bug-fixing team tested against a single-agent baseline on hidden tests, where a docstring gate in code took the team's false claims to zero in a re-run. |
| **DADA4** | [Cloud Security Agent](https://github.com/atharvapatil301/Cloud-Security-Agent) · [live demo](https://cloud-security-agent-emaq.onrender.com/) | Human-in-the-loop agent graph with approval interrupts, durable Postgres state and long-term memory | A security agent where a person approves every action, reply and memory write, red-teamed live with prompt injection and memory poisoning. |

---


## Shared stack

- **Agents and orchestration:** LangChain 1.x, LangGraph (including `interrupt()` human-in-the-loop), deepagents
- **State and memory:** Supabase Postgres (`PostgresSaver` checkpoints, `PostgresStore` long-term memory)
- **Models:** Google Gemini (chat), Cloudflare Workers AI (decision model and embeddings)
- **Retrieval:** Pinecone, BM25, Cohere Rerank
- **Execution:** Daytona and Docker sandboxes
- **Apps and hosting:** Gradio, FastAPI, Render



Each project has its own README with the architecture, results, and instructions for running and deploying it.
