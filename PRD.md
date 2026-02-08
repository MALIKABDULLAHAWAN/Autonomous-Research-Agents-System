# Enhanced PRD: Autonomous Research Agent System (Research Galaxy)
**Status:** Lab 1 Submission Candidate

## 1. Detailed Problem Statement
### The Industrial Bottleneck
In the current information-dense industrial environment, "manual research" has become a scalability blocker. Professionals in FinTech, Healthcare, and HR face the **"fragmentation trap"**:
- **Discovery Latency:** Finding relevant papers or news takes hours of manual filtering.
- **Verification Friction:** Cross-checking facts against primary sources is manual and prone to human error.
- **Synthesis Fatigue:** Summarizing 20+ sources into a coherent 2-page report is the highest cognitive load.

**The Solution:** An agentic system that moves beyond simple Retrieval (RAG) to **Active Reasoning**. It doesn't just find documents; it evaluates them and decides if they answer the user's high-level goal.

---

## 2. User Personas & Workflows
| Persona | Pain Point | System Workflow |
|---------|------------|-----------------|
| **Market Analyst** | Rapidly shifting competitor landscapes. | **Continuous Pulse:** The agent monitors news, extracts specific "movements," and updates a live dashboard. |
| **Academic Student** | Sifting through hundreds of arXiv papers. | **Lit-Review Agent:** The agent reads abstracts, ranks by relevancy, and synthesizes a "state-of-the-field" report. |
| **Sales Rep** | Prepping for a client meeting in < 15 mins. | **Quick-Brief Agent:** Given a company name, the agent pulls financial data, recent news, and creates a "strategic talking points" doc. |

---

## 3. Success Metrics (KPIs)
To move beyond subjective "good results," we use quantified metrics:
- **Coverage Score:** (Number of unique sub-topics identified) / (Total relevant topics available). Goal: >85%.
- **Citation Fidelity:** % of citations that link to a valid, reachable source. Goal: 100%.
- **Decision Efficiency:** Number of LangGraph loops required to reach a "Sufficient" state. Lower is better.
- **User Satisfaction (v/s Manual):** Time saved for a standard 10-source research task. Goal: >75% time reduction.

---

## 4. Agentic Interaction: The Toolbox
### Perceive (Extraction)
- **Tool:** `SearchAPI` + `TrafilaturaScraper`.
- **Boundary:** Only extracts body text; ignores navigation/ads to save context window.

### Reason (Planning)
- **Model:** Groq Llama 3.1 70B for the "Brain" (Orchestrator); 8B for "Task" nodes.
- **Boundary:** Max 5 refinement loops to prevent API cost overruns.

### Execute (Action)
- **Tool:** `MarkdownGenerator` + `VectorStoreUpsert`.
- **Boundary:** Files are written to the `research_outputs/` directory with standardized naming conventions.
