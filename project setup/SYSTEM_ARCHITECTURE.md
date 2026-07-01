# 🏗️ System Architecture - Modern Academy AI Voice Agent

Below is the flowchart representing the complete end-to-end system architecture of the AI Voice Agent. You can use this for your portfolio!

**How to generate the image:**
Copy the code inside the block below and paste it into [Mermaid Live Editor](https://mermaid.live/) to generate a high-quality, professional flowchart.

```mermaid
graph TD
    %% Styling
    classDef user fill:#3b82f6,stroke:#1d4ed8,stroke-width:2px,color:#fff,rx:10px,ry:10px;
    classDef telephony fill:#f97316,stroke:#ea580c,stroke-width:2px,color:#fff,rx:10px,ry:10px;
    classDef core fill:#8b5cf6,stroke:#6d28d9,stroke-width:2px,color:#fff,rx:10px,ry:10px;
    classDef database fill:#10b981,stroke:#047857,stroke-width:2px,color:#fff,rx:10px,ry:10px;
    classDef automation fill:#ec4899,stroke:#be185d,stroke-width:2px,color:#fff,rx:10px,ry:10px;
    classDef notify fill:#22c55e,stroke:#166534,stroke-width:2px,color:#fff,rx:10px,ry:10px;

    %% Nodes
    A[📞 Caller / User]:::user
    B[Exotel Telephony]:::telephony
    C[FastAPI Webhook Server]:::core
    D[AI Voice Agent \n Python, Groq LLM, Whisper STT, Edge-TTS]:::core
    E[RAG Knowledge Base \n ChromaDB]:::database
    F[Google Sheets CRM]:::database
    G[n8n Automation \n Follow-up Scheduler]:::automation
    H[WhatsApp API]:::automation
    I[📱 Caller WhatsApp]:::notify
    J[👨‍💼 Admin/Counselor WhatsApp]:::notify

    %% Connections
    A <-->|Voice Call| B
    B <-->|Audio Stream / Webhook| C
    C <-->|Process Call| D
    D <-->|Retrieve Context| E
    D -->|Post-Call Summary & Outcome| F
    F -->|Trigger Webhook| G
    G -->|Call API| H
    H -->|Send Thanks & Info| I
    H -->|Send Lead Alert| J
```
