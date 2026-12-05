# 🤖 SupportMind AI

### Never Solve It Twice.

**An Agentic Customer Support Platform | Multi-Agent AI | Shared Memory | Human-in-the-Loop**

SupportMind AI is an intelligent multi-agent customer support platform that coordinates specialized AI agents to understand customer issues, retrieve relevant knowledge, generate resolutions, and improve support consistency through human-supervised review.

<p align="center">
  <a href="https://youtu.be/R-caZrOiK9U">
    <img src="https://img.youtube.com/vi/R-caZrOiK9U/maxresdefault.jpg" alt="SupportMind AI — Project Demo" width="90%">
  </a>
</p>

<p align="center">
  ▶️ <a href="https://youtu.be/R-caZrOiK9U"><strong>Watch the Complete Project Demo</strong></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-Backend-blue?logo=python" alt="Python">
  <img src="https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi" alt="FastAPI">
  <img src="https://img.shields.io/badge/React-Frontend-61DAFB?logo=react" alt="React">
  <img src="https://img.shields.io/badge/Vite-Frontend-646CFF?logo=vite" alt="Vite">
  <img src="https://img.shields.io/badge/Google_ADK-Multi--Agent-orange" alt="Google ADK">
  <img src="https://img.shields.io/badge/LiteLLM-LLM_Integration-purple" alt="LiteLLM">
  <img src="https://img.shields.io/badge/OpenRouter-AI_Models-black" alt="OpenRouter">
  <img src="https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite" alt="SQLite">
  <img src="https://img.shields.io/badge/MCP-Integration-blueviolet" alt="MCP">
</p>

---

## 📌 Overview

Traditional customer support systems often struggle with repeated issues, fragmented customer history, inconsistent responses, and limited knowledge reuse.

**SupportMind AI** addresses these challenges through a coordinated network of four specialized AI agents, persistent customer memory, shared knowledge, and a human-in-the-loop review process.

Rather than treating every support request as an isolated problem, the platform uses available customer context and previously approved knowledge to help generate more consistent resolutions.

### 🎯 Project Objectives

- Reduce repetitive support investigation.
- Reuse previously approved resolutions.
- Maintain customer-specific support history.
- Coordinate specialized AI agents.
- Introduce human oversight into AI-generated responses.
- Improve visibility into support operations and recurring issues.

---

## 🚨 Problem Statement

Customer support teams frequently encounter:

- Repeated customer problems requiring similar investigations.
- Difficulty discovering and reusing previous solutions.
- Fragmented customer information and support knowledge.
- Inconsistent responses across support interactions.
- Limited visibility into recurring issues.
- The need to review AI-generated responses before trusting them.

## 💡 Our Solution

SupportMind AI combines customer understanding, memory retrieval, resolution generation, and response evaluation into one coordinated workflow.

The platform brings together:

- Four specialized AI agents.
- SQLite-based customer history and shared knowledge.
- OpenRouter and LiteLLM for LLM integration.
- Meko MCP integration for external knowledge context.
- Human approval and rejection of proposed resolutions.
- A React-based dashboard for support operations and analytics.

---

## 🏗️ System Architecture

The platform follows a multi-agent architecture in which each agent has a specialized responsibility.

```mermaid
flowchart TD
    A["Customer Query"] --> B["Customer Agent"]
    B --> C["Memory Agent"]

    C <--> D[("SQLite Database<br/>Customer History & Shared Knowledge")]
    C <--> M["Meko MCP<br/>External Knowledge Context"]

    C --> E["Resolution Agent"]
    M --> E

    E --> F["Review Agent"]
    F --> G["Support Ticket<br/>Pending Review"]

    G --> H{"Human Review"}

    H -->|Approve| I["Approved Resolution"]
    H -->|Reject| J["Rejected Resolution"]

    I --> K["Local Shared Knowledge"]
    K --> C
```

### 🧠 The Four AI Agents

| Agent | Responsibility |
|---|---|
| **Customer Agent** | Understands customer queries and identifies relevant issue details. |
| **Memory Agent** | Retrieves customer history, local shared knowledge, and available external context. |
| **Resolution Agent** | Generates practical support resolutions or requests missing information. |
| **Review Agent** | Evaluates response accuracy, completeness, safety, clarity, and professionalism. |

---

## 🔄 How It Works

```mermaid
flowchart TD
    A["1. Customer submits a query"] --> B["2. Customer Agent analyzes the issue"]
    B --> C["3. Memory Agent retrieves context"]
    C --> D["4. Resolution Agent proposes a solution"]
    D --> E["5. Review Agent evaluates the response"]
    E --> F["6. Support ticket is created"]
    F --> G{"7. Human Review"}
    G -->|Approve| H["8. Save approved knowledge"]
    G -->|Reject| I["Rejected ticket"]
    H --> J["9. Reuse knowledge in future requests"]
    J --> C
```

1. A customer submits a support request.
2. The Customer Agent analyzes the issue.
3. The Memory Agent retrieves relevant customer history and available knowledge.
4. The Resolution Agent generates a proposed resolution.
5. The Review Agent evaluates the response.
6. A support ticket is created for review.
7. A human reviewer approves or rejects the proposed resolution.
8. Approved resolutions can be retained in local shared knowledge.
9. Relevant stored knowledge can be reused in future support interactions.

---

## ✨ Key Features

### 1. 🧠 Multi-Agent AI Collaboration
Four specialized agents collaborate to understand, investigate, resolve, and review customer issues.

### 2. 💾 Shared Knowledge Memory
Approved resolutions can be stored in SQLite and retrieved during future support interactions.

### 3. 👤 Customer History
Maintains customer-specific support history to provide additional context when resolving issues.

### 4. 🛡️ Human-in-the-Loop Review
Support reviewers can approve or reject AI-generated resolutions before they become trusted local knowledge.

### 5. 🎫 Ticket Management
View support tickets, customer information, issue descriptions, priorities, and review statuses.

### 6. 🔁 Repeat-Issue Tracking
Tracks recurring support issues to help identify repeated customer problems.

### 7. 📊 Support Analytics
Provides visibility into ticket activity, approved tickets, repeat issues, and response-time metrics.

### 8. 🌐 Meko MCP Integration
Connects the Memory Agent to available external knowledge context through Meko MCP.

### 9. 🔄 Knowledge Synchronization
Provides synchronization status monitoring and retry functionality for supported Meko workflows.

### 10. ⚙️ Support Workspace Settings
Includes profile settings, notification preferences, AI response review preferences, and appearance-related settings.

---

## 🖥️ Application Preview

Explore the SupportMind AI workspace and its customer support operations.

### 01. Overview Dashboard

![SupportMind AI Overview Dashboard](docs/overview.png)

The overview dashboard provides a central view of support activity, ticket statistics, recurring issues, response-time metrics, and the four-agent network.

### 02. AI Support Chat

![SupportMind AI Chat and Agent Workflow](docs/ai-support-chat.png)

Interact with the coordinated AI support system and observe how the four agents contribute to a reviewed response.

### 03. Ticket Management

![SupportMind AI Ticket Management](docs/tickets.png)

Review support tickets, monitor their status, and approve or reject pending AI-generated resolutions.

### 04. Analytics Dashboard

![SupportMind AI Analytics Dashboard](docs/analytics.png)

Monitor ticket statistics, approved resolutions, recurring issues, response-time metrics, and agent workflow status.

### 05. Workspace Settings

![SupportMind AI Workspace Settings](docs/settings.png)

Manage profile information, notifications, AI response review preferences, and workspace settings.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Languages | Python, JavaScript |
| Backend Framework | FastAPI |
| Frontend Framework | React |
| Frontend Tooling | Vite |
| Agent Framework | Google Agent Development Kit (ADK) |
| LLM Integration | LiteLLM, OpenRouter |
| Agent Communication | Model Context Protocol (MCP) |
| External Knowledge | Meko MCP |
| Database | SQLite |
| API Architecture | REST API |

---

## 📁 Project Structure

```text
SupportMind-AI/
│
├── backend/
│   ├── support_agents/
│   │   ├── customer_agent.py
│   │   ├── memory_agent.py
│   │   ├── resolution_agent.py
│   │   ├── review_agent.py
│   │   ├── coordinator_agent.py
│   │   ├── memory_store.py
│   │   ├── meko_toolset.py
│   │   └── meko_publisher.py
│   │
│   ├── main.py
│   └── requirements.txt
│
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   ├── App.jsx
│   │   ├── App.css
│   │   ├── index.css
│   │   └── main.jsx
│   ├── package.json
│   └── vite.config.js
│
├── docs/
│   ├── overview.png
│   ├── ai-support-chat.png
│   ├── tickets.png
│   ├── analytics.png
│   └── settings.png
│
└── .gitignore
```

---

## 🚀 Getting Started

### Prerequisites

- Python 3.10+
- Node.js and npm
- OpenRouter API key
- Meko API key, if enabling Meko integration

### 1. Clone the Repository

```bash
git clone https://github.com/arish096/SupportMind-AI.git
cd SupportMind-AI
```

### 2. Backend Setup

```bash
cd backend
python -m venv .venv
```

Activate the virtual environment.

**Windows PowerShell:**

```powershell
.\.venv\Scripts\Activate.ps1
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Create a `.env` file in the backend directory:

```env
OPENROUTER_API_KEY=your_openrouter_api_key

# Optional: required when Meko integration is enabled
MEKO_API_KEY=your_meko_api_key
```

Start the backend:

```bash
uvicorn main:app --reload
```

Backend: `http://127.0.0.1:8000`

API documentation: `http://127.0.0.1:8000/docs`

### 3. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Frontend: `http://localhost:5173`

### 4. Try the Application

1. Open the frontend application.
2. Submit a customer support query.
3. Observe the AI-generated response.
4. Navigate to the Tickets section.
5. Review and approve or reject a pending resolution.
6. Explore customer history and analytics.
7. If Meko is configured, check the synchronization status.

---

## 🧪 Testing & Validation

Key workflows to validate include:

- Multi-agent support request processing.
- Customer history retrieval.
- Local shared knowledge retrieval.
- AI-generated response evaluation.
- Support ticket creation.
- Human approval and rejection.
- Approved resolution storage.
- Repeat-issue tracking.
- Analytics API and dashboard integration.
- Meko MCP connection and context retrieval.
- Knowledge synchronization status and retry workflows.

---

## ⚙️ Engineering Considerations & Limitations

SupportMind AI is an evolving prototype. Current implementation limitations include:

- Local shared knowledge retrieval uses basic lexical matching rather than advanced semantic search.
- Repeat-issue detection uses a simplified matching approach.
- Token usage in analytics is estimated rather than sourced from actual provider billing records.
- The weekly support activity chart is illustrative because daily historical data is not yet provided by the API.
- Meko MCP functionality depends on external service availability and configuration.
- External knowledge publishing needs stronger sanitization to exclude internal review notes and unsuitable content.

These limitations represent opportunities for future engineering improvements.

---

## 🔮 Future Roadmap

- Semantic knowledge retrieval using vector embeddings.
- More robust duplicate and similar-issue detection.
- Advanced analytics using actual provider usage data.
- Improved knowledge management and review workflows.
- Stronger sanitization and validation for external knowledge publishing.
- Expanded MCP integrations.
- Additional customer support platform integrations.
- Production-ready authentication, monitoring, and deployment.

---

## 👨‍💻 About the Developer

**Arish Islam**

Student Developer | Web Development | AI & Multi-Agent Systems

Interested in building practical AI applications, intelligent automation systems, and software products that solve real-world problems.

- GitHub: [@arish096](https://github.com/arish096)
- Project: [SupportMind AI](https://github.com/arish096/SupportMind-AI)
- Demo: [Watch on YouTube](https://youtu.be/R-caZrOiK9U)
- Email: [arishislam096@gmail.com](mailto:arishislam096@gmail.com)

---

<p align="center">
  <strong>SupportMind AI — Never Solve It Twice.</strong>
  <br>
  Built with curiosity, experimentation, and a passion for practical AI.
  <br><br>
  ⭐ If you find this project interesting, consider starring the repository!
</p>
