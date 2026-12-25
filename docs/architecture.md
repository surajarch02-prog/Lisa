# Architecture (draft)

This is a high-level plan. It is not a description of finished software.

```mermaid
flowchart TD
    U[User: text, later voice] --> C[Core: context and memory]
    C --> B[Permission and safety boundary]
    B --> M[Local AI model]
    B --> T[Tools, added one at a time]
    C --> D[(Local database)]
```

| Part | Job |
|---|---|
| Core | Builds context and retrieves memory |
| Boundary | Checks permission before any action |
| Local AI | Generates replies on the device |
| Tools | Extra features, each added after review |
