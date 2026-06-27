```mermaid
flowchart TD
    Upload(["PDF uploaded to Blob Storage(pdfs container)"])
    Client["pdf_blob_triggerClient Function"]
    Orch["pdf_orchestratorOrchestrator"]

    Upload -- "Blob trigger fires" --> Client
    Client -- "Starts orchestrator" --> Orch

    Orch --> Text["extract_textActivity"]
    Orch --> Meta["extract_metadataActivity"]
    Orch --> Stats["analyze_statisticsActivity (blueprint)"]
    Orch --> Sensitive["detect_sensitive_dataActivity (blueprint)"]

    Text --> FanIn{{"Fan-Intask_all() waits for all 4"}}
    Meta --> FanIn
    Stats --> FanIn
    Sensitive --> FanIn

    FanIn --> Combine["combine_resultsActivity"]
    Combine --> Store["store_reportActivity"]
    Store --> Done(["Report stored inPDFAnalysisResults table"])

    Done -. "query results" .-> HTTP["get_pdf_resultsHTTP Function"]

    style Upload fill:#4a9eff,stroke:#2d7ad4,color:#fff
    style Client fill:#f5a623,stroke:#d48b1a,color:#fff
    style Orch fill:#9b59b6,stroke:#7d3c98,color:#fff
    style Text fill:#2ecc71,stroke:#27ae60,color:#fff
    style Meta fill:#2ecc71,stroke:#27ae60,color:#fff
    style Stats fill:#2ecc71,stroke:#27ae60,color:#fff
    style Sensitive fill:#2ecc71,stroke:#27ae60,color:#fff
    style FanIn fill:#e67e22,stroke:#d35400,color:#fff
    style Combine fill:#1abc9c,stroke:#16a085,color:#fff
    style Store fill:#1abc9c,stroke:#16a085,color:#fff
    style Done fill:#27ae60,stroke:#1e8449,color:#fff
    style HTTP fill:#3498db,stroke:#2980b9,color:#fff
```
