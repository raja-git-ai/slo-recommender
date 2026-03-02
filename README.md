# SLO Recommender Agent

An AI-driven system to recommend Service Level Objectives (SLOs) based on microservice topology, historical metrics, and operational runbooks.

## 🎯 Purpose
The **SLO Recommender Agent** automates the complex task of defining reliability targets for modern microservices. It transforms passive monitoring into active reliability management by synthesizing structural dependencies, performance trends, and human operational knowledge into actionable, context-aware recommendations.

## ⚠️ The Challenge: Why SLOs are Hard for Organizations
Defining SLOs is often cited as the "hardest part of SRE." Organizations face several critical bottlenecks:
*   **The "SLO Paradox":** Teams often set SLOs based on what they *wish* to achieve rather than what their infrastructure *actually* supports, leading to constant alert fatigue or ignored targets.
*   **Cognitive Overload:** Assessing the reliability of a single service requires correlating data across:
    *   **Topology:** Who calls me? Who do I call? (Blast Radius)
    *   **Metrics:** What is my P99 latency during peak hours?
    *   **Runbooks:** What are the known failure modes and recovery procedures?
*   **Drift at Scale:** In a microservice environment with hundreds of daily deployments, static SLOs become obsolete almost immediately as service dependencies and traffic patterns shift.
* **Lack of Standardization:** Different teams use different SLO formats and thresholds, making it difficult to compare and track reliability across the organization.
* **Siloed Knowledge:** Critical reliability knowledge is often trapped in individual engineers' heads or scattered across disparate documents, making it difficult to access and utilize effectively.
* **Slow Onboarding:** New engineers take months to understand the complex interdependencies of the system and how to define meaningful SLOs.
* **Reactive Culture:** Organizations often define SLOs reactively during incident post-mortems rather than proactively during development.
* **Inconsistent SLO Quality:** Without a standardized approach, SLO quality varies significantly across teams, leading to inconsistent reliability levels throughout the organization.
* **Difficulty in Measuring SLO Compliance:** Without a standardized approach, it is difficult to measure and track SLO compliance across the organization.
* **Difficulty in Aligning SLOs with Business Objectives:** Without a standardized approach, it is difficult to align SLOs with business objectives.
* **More Details in this article:** - [The Future of SLOs in DevOps: Navigating Common Pitfalls in SLO Management](https://dev.to/squadcast/the-future-of-slos-in-devops-navigating-common-pitfalls-in-slo-management-1fi0)

## 🚀 Why This Must Be Solved
Without automated, data-driven SLO recommendations, organizations suffer from:
1.  **Fragmented Reliability:** Inconsistent targets across teams lead to "cascading failures" where a low-tier service breaks a high-tier caller.
2.  **Burnout:** Engineers spend hours in manual "context-gathering" meetings instead of building resilient features.
3.  **Customer Trust Erosion:** Unrealistic SLOs lead to missed customer expectations and lost revenue.

## 💼 Business Use Case
*   **Reduced Operational Toil:** Eliminates the manual effort required to gather metrics and documentation for SLO definition.
*   **Data-Driven Reliability:** Prevents "Heroic SLOs" (arbitrary targets) by grounding recommendations in actual historical performance and physical infrastructure constraints.
*   **Faster Decision Making:** Provides SREs with immediate reasoning and linked runbooks, reducing the time spent on context-gathering during planning or incident reviews.
*   **Scalable Governance:** Standardizes SLO quality across hundreds of microservices through automated, consistent reasoning.

## Architecture

-   **Backend**: FastAPI (Python)
-   **Frontend**: React (Vite)
-   **Graph DB**: Neo4j (Service Topology)
-   **Vector DB**: ChromaDB (Runbooks)
-   **Metrics DB**: SQLite (Time-series data)
-   **LLM**: Ollama (Reasoning)

## Prerequisites

1.  **Neo4j**: Local instance running at `bolt://localhost:7687`.
2.  **Ollama**: running at `http://localhost:11434` (Model: `mistral` pulled).
3.  **Python 3.9+** & **Node.js 16+**.

## Setup & Run

## Documentation

-   [Code Architecture & Flow Explained](documents/ArchDesign/architecture.md)
-   [Code Flow Diagram](documents/ArchDesign/codeflow.png)
-   [Architecture & System Design - Diagram](documents/ArchDesign/SLORecommendation.png)
-   [Architecture & System Design - Draw.io file](documents/ArchDesign/SLORecommendation.drawio)
-   [Architecture & System Design - Explanation](documents/Documentation/ArchExplanation.md)


## Setup & Run

The project includes helper scripts for easy startup.

### 1. Backend

```bash
./run_backend.sh
```
This script will:
*   Create a python virtual environment.
*   Install dependencies.
*   Generate fresh synthetic data for Neo4j, ChromaDB, and SQLite.
*   Start the FastAPI server at `http://localhost:8000`.

### 2. Frontend

```bash
./run_frontend.sh
```
This script will:
*   Install npm dependencies.
*   Start the React dev server.

Visit `http://localhost:5174` to use the application.

## Usage

1.  Select a service from the input box (e.g., `PaymentService`, `Frontend`, `CartService`).
2.  Click **Get Recommendation**.
3.  View the generated SLOs, reasoning, and relevant runbooks.
4.  Explore the service topology in the graph view.



https://github.com/user-attachments/assets/13406842-48c0-415c-b831-3600e837b728


