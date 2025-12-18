# Groww Fee Explanation Agent

This agent explains financial fees for common user actions using only official sources. It is built on **n8n** and utilizes a **RAG (Retrieval-Augmented Generation)** architecture to ensure accuracy.

## Scenarios Covered
The agent handles the following three specific fee scenarios:

| Scenario | Key Clarifications Asked | Source URL |
| :--- | :--- | :--- |
| **1. ELSS Lock In & Exit Load** | ELSS vs Non-ELSS? | [Groww Value Fund](https://groww.in/mutual-funds/groww-value-fund-direct-growth) |
| **2. Brokerage / DP charges** | Delivery vs Intraday? | [Groww Large Cap Fund](https://groww.in/mutual-funds/groww-large-cap-fund-direct-growth)* |
| **3. SIP Mandate fees / cancellation** | SIP vs Lumpsum? | [Groww Liquid Fund](https://groww.in/mutual-funds/groww-liquid-fund-direct-growth)* |

*\*Note: URLs are treated as proper official sources as per the assignment instructions, even if acting as proxies for general charges.*

## Architecture
1.  **Ingestion**: Official URLs are scraped and stored in an In-Memory Vector Store.
2.  **Reasoning**: An **n8n AI Agent Node** classifies the user query, asks clarifying questions if needed, and retrieves specific facts.
3.  **Output**: A strict ≤6 bullet point summary with "Last checked: [Date]" and citations.

## MCP Actions (Approval Gated)
The agent performs three administrative actions **only after** the user explicitly approves the generated summary via a Human in the Loop (hitl) gate.

1.  **Append to Notes**:
    -   Format: `{date, scenario, bullets, links}`
    -   Target: Local File / Google Doc
2.  **Draft Support Email**:
    -   **State**: Draft (INBOX) - *Does NOT auto-send*.
    -   Target: `support@groww.in` (simulated).
3.  **Log Audit Trail**:
    -   Format: `{who: "Agent", when: ISO_Timestamp, what: "Generated fee explanation..."}`
    -   Target: Google Sheets / CSV.

## Key Constraints
-   **Facts Only**: No external knowledge or hallucinations. Information comes *strictly* from the provided URLs.
-   **No Recommendations**: The agent does not advise on buying/selling.
-   **Zero PII**: No personal user data is requested or stored.


## Workflow Overview

![Workflow Overview](Workflow.png)

## Doc Overview

![Doc Overview](Doc.png)

## Email Overview

![Email Overview](Email.png)