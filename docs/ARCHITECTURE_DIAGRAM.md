<!-- git-diagrams:17d3c83fa3d19297 -->
# Architecture

This repository contains simple text backup and text documents used for DevOps training purposes. The provided files are static text documents rather than active runtime services.

```mermaid
flowchart TD
  subgraph G1["Training Files"]
    n0["Text Document<br/>[NewTextDocument.txt]"]:::k_other
    n1["Backup Text Document<br/>[New Text Document.txt.bak]"]:::k_other
  end
  classDef k_client fill:#2e1065,stroke:#a78bfa,color:#ede9fe
  classDef k_service fill:#1e1b4b,stroke:#818cf8,color:#e0e7ff,stroke-width:2px
  classDef k_provider fill:#422006,stroke:#d4a72c,color:#fef3c7
  classDef k_external fill:#0c4a6e,stroke:#38bdf8,color:#e0f2fe
  classDef k_datastore fill:#431407,stroke:#f59e0b,color:#fde68a
  classDef k_sync fill:#052e16,stroke:#22c55e,color:#dcfce7
  classDef k_job fill:#450a0a,stroke:#f87171,color:#fee2e2
  classDef k_config fill:#1c2028,stroke:#64748b,color:#e2e8f0
  classDef k_other fill:#1c2028,stroke:#475569,color:#cbd5e1
```
