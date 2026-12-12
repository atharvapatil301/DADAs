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

## What each project is about

### DADA1: Trip Planner Agent
A conversational agent that plans and refines day trips from live weather, event and web-search data, then turns the conversation into a structured itinerary. Its tools report what they *don't* have, and the agent relays it: ambiguous city names, forecasts past 16 days, unpublished ticket prices, UTC vs. local-time date filters.

### DADA2: SEC Filings Agent
A retrieval-augmented agent over the 10-K filings of NVIDIA, AMD and Micron. These three companies describe the same risks in nearly the same words every year, which defeats plain similarity search. A decision model classifies each question, picks a retrieval strategy for it (metadata filter, multi-query fusion, reranking or hybrid BM25), and diagnoses whether the passages it found are enough.

### DADA3: Bug-Fixing Agent Team
A team of agents that works through a repository's open issues. Triage labels each issue, one fixer–verifier pair per bug works in parallel, and a sandboxed verifier that never sees the diff checks each fix. A controlled experiment against a single deep agent showed the verifier was only as good as the test it wrote. That finding led to a code-level gate that enforces the docstring specification.

### DADA4: Cloud Security Agent
An agent that investigates storage folders an employee has made public, and decides whether each one is safe to stay public. Approval is enforced in code, not in the prompt: the graph pauses with `interrupt()` before every action, every reply and every memory write, and cases survive restarts in Postgres. A 48-run experiment found memory made no measurable difference, but showed how the agent fails: it handled exposed folders correctly in only 1 of 24 runs, mostly by blocking whole projects the company's pages depend on. A live attack on the deployed app showed memory cutting both ways: a wrongly approved case taught the agent a prompt-injection trick, and one correction taught it the defence.

---

## Shared stack

- **Agents and orchestration:** LangChain 1.x, LangGraph (including `interrupt()` human-in-the-loop), deepagents
- **State and memory:** Supabase Postgres (`PostgresSaver` checkpoints, `PostgresStore` long-term memory)
- **Models:** Google Gemini (chat), Cloudflare Workers AI (decision model and embeddings)
- **Retrieval:** Pinecone, BM25, Cohere Rerank
- **Execution:** Daytona and Docker sandboxes
- **Apps and hosting:** Gradio, FastAPI, Render



Each project has its own README with the architecture, results, and instructions for running and deploying it.
