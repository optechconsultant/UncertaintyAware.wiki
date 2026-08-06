# System overview

```mermaid
flowchart TD
    classDef external fill:#2d333b,stroke:#adb5bd,stroke-width:1px,stroke-dasharray: 5 5,color:#cdd9e5
    classDef core fill:#1f6feb,stroke:#388bfd,stroke-width:2px,color:#ffffff
    classDef config fill:#d29922,stroke:#e3b341,stroke-width:2px,color:#ffffff
    classDef output fill:#238636,stroke:#2ea043,stroke-width:2px,color:#ffffff

    app(["User or Application"]):::external
    llm["LLM / RAG System"]:::external

    subgraph ConformalGuard ["🛡️ ConformalGuard Middleware"]
        direction TB
        adapter["Adapter"]:::core
        scorer["Non-conformity Scorer"]:::core
        flagger["Flagger"]:::core
        logger["Logger"]:::core
        dashboard["Dashboard"]:::core
    end

    state[("pipeline_state.json")]:::config
    route{"PASS, REVIEW, <br/> or FLAG"}:::output

    app --> llm
    llm --> adapter
    adapter --> scorer
    scorer --> flagger
    flagger --> route
    flagger --> logger
    logger --> dashboard

    state -.->|Reads state| scorer
    state -.->|Reads thresholds| flagger
```
