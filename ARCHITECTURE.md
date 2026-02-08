# System Architecture: LangGraph Orchestration

Since I encountered a temporary service limit for direct PNG generation, I have provided a professional **Mermaid.js** diagram below. You can copy this code into the [Mermaid Live Editor](https://mermaid.live/) to generate a high-resolution `Architecture_Diagram.png` for your submission.

## LangGraph Workflow Diagram

```mermaid
graph TD
    %% Define Styles
    classDef orchestrator fill:#f9f,stroke:#333,stroke-width:2px;
    classDef agent fill:#bbf,stroke:#333,stroke-width:1px;
    classDef tool fill:#dfd,stroke:#333,stroke-width:1px;
    classDef state fill:#ffd,stroke:#333,stroke-width:1px;

    %% Nodes
    User([User Query]) --> Start[Start Node]
    
    subgraph State_Management ["State & Context Management"]
        State[(System State: Docs, Findings, History)]
    end

    subgraph LangGraph_Orchestrator ["LangGraph Orchestrator"]
        Start --> Q_Exp[Query Expansion Agent]
        Q_Exp --> Search[Web Search Agent]
        Search --> Extract[Content Extractor Agent]
        Extract --> Analysis[Core Analysis Agent]
        
        %% Conditional Edges
        Analysis -- "Incomplete Info" --> Q_Exp
        Analysis -- "Validated" --> FactCheck[Fact-Checking Agent]
        
        FactCheck --> Synthesis[Synthesis Agent]
        Synthesis --> QA[Quality Assurance Agent]
    end

    %% External Tools
    Search <--> DDG[DuckDuckGo API]
    Extract <--> Scraping[Trafilatura / BeautifulSoup]
    Analysis <--> Groq[Groq Llama 3.1 LLM]
    FactCheck <--> Chroma[(ChromaDB Vector Store)]
    
    %% End
    QA -- "Score < 80" --> Synthesis
    QA -- "Score >= 80" --> End([Final Research Report])

    %% Assignments
    class Start,LangGraph_Orchestrator orchestrator;
    class Q_Exp,Search,Extract,Analysis,FactCheck,Synthesis,QA agent;
    class DDG,Scraping,Groq,Chroma tool;
    class State state;
```

## Component Description
1. **User Query:** The entry point where the user defines the research topic.
2. **State Management:** A centralized object that tracks all findings, source list, and agent outputs throughout the graph lifecycle.
3. **Conditional Edges:** The "Reasoning" engine of LangGraph. If the `Analysis Agent` finds the data insufficient, it triggers a loop back to `Query Expansion` for broader searching.
4. **Fact-Checking (RAG):** Uses ChromaDB to ensure every claim in the report is grounded in the retrieved documents, preventing hallucinations.
5. **Quality Assurance:** A final "Supervisor" node that scores the report. If quality is low, it requests a rewrite from the `Synthesis Agent`.
