# System overview

```mermaid
flowchart TD
    app(["User or Application"])
    llm["LLM / RAG System"]

    app --> llm
    llm --> adapter

    subgraph ConformalGuard ["ConformalGuard Middleware"]
        adapter["Adapter"]
        state[("pipeline_state.json")]
        
        scorer["Non-conformity Scorer"]
        flagger["Flagger"]
        logger["Logger"]
        dashboard["Dashboard"]
        
        adapter --> scorer
        state -.->|Reads state| scorer
        
        scorer --> flagger
        state -.->|Reads thresholds| flagger
        
        flagger --> logger
        logger --> dashboard
    end

    route{"PASS, REVIEW, <br/> or FLAG"}
    
    flagger --> route
```
