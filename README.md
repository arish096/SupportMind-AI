# 🤖 SupportMind AI

### Never Solve It Twice.

**An Agentic Customer Support Platform | Multi-Agent AI | Shared Memory | Human-in-the-Loop**

SupportMind AI is an intelligent multi-agent customer support platform that coordinates specialized AI agents to understand customer issues, retrieve relevant knowledge, generate resolutions, and improve support consistency through human-supervised review.

\<p align="center">
&#x20; \<a href="[https://youtu.be/R-caZrOiK9U](https://youtu.be/R-caZrOiK9U)">
&#x20;   \<img src="[https://img.youtube.com/vi/R-caZrOiK9U/maxresdefault.jpg](https://img.youtube.com/vi/R-caZrOiK9U/maxresdefault.jpg)" alt="SupportMind AI - Project Demo" width="90%">
&#x20; \</a>
\</p>

\<p align="center">
&#x20; \<b>▶ Watch the Project Demo\</b>
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/Python-Backend-blue?logo=python](https://img.shields.io/badge/Python-Backend-blue?logo=python)" alt="Python">
&#x20; \<img src="[https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi)" alt="FastAPI">
&#x20; \<img src="[https://img.shields.io/badge/React-Frontend-61DAFB?logo=react](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react)" alt="React">
&#x20; \<img src="[https://img.shields.io/badge/Google_ADK-Multi--Agent-orange](https://img.shields.io/badge/Google_ADK-Multi--Agent-orange)" alt="Google ADK">
&#x20; \<img src="[https://img.shields.io/badge/LiteLLM-LLM_Integration-purple](https://img.shields.io/badge/LiteLLM-LLM_Integration-purple)" alt="LiteLLM">
&#x20; \<img src="[https://img.shields.io/badge/OpenRouter-AI_Models-black](https://img.shields.io/badge/OpenRouter-AI_Models-black)" alt="OpenRouter">
&#x20; \<img src="[https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite](https://img.shields.io/badge/SQLite-Database-003B57?logo=sqlite)" alt="SQLite">
\</p>

---

## 📌 Overview

Customer support teams frequently encounter similar problems, but previous solutions and customer context are often difficult to reuse.

**SupportMind AI** addresses this challenge through a coordinated team of four specialized AI agents, persistent customer history, shared knowledge, and a human-in-the-loop review process.

Instead of treating every customer request as an isolated problem, SupportMind AI uses available context and previously approved knowledge to help generate more consistent support resolutions.

### 🎯 Core Objectives

- Reduce repetitive support investigation.
- Reuse previously approved resolutions.
- Maintain customer-specific support history.
- Coordinate specialized AI agents.
- Introduce human oversight into AI-generated resolutions.
- Improve visibility into support activity and recurring issues.

---

## 🚨 The Problem

Traditional customer support workflows can face several challenges:

- Repeated customer issues require similar investigation.
- Previous solutions are difficult to discover and reuse.
- Customer information and support knowledge can become fragmented.
- Responses may vary between support interactions.
- Support teams need better visibility into recurring issues.
- AI-generated responses require appropriate human oversight.

## 💡 The Solution

SupportMind AI brings customer understanding, memory retrieval, resolution generation, and response evaluation into one coordinated workflow.

The platform combines:

- Four specialized AI agents.
- Persistent SQLite-based customer history and shared knowledge.
- OpenRouter and LiteLLM for LLM integration.
- Meko MCP integration for external knowledge context.
- Human approval and rejection of pending resolutions.
- A React dashboard for support operations and analytics.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A["Customer Query"] --> B["Customer Agent"]
    B --> C["Memory Agent"]

    C <--> D[("SQLite Database<br/>Customer History & Shared Knowledge")]
    C <--> M["Meko MCP<br/>External Knowledge Context"]

    D --> E["Resolution Agent"]
    M --> E

    E --> F["Review Agent"]
    F --> G["Support Ticket<br/>Pending Review"]

    G --> H{"Human Review"}

    H -->|Approve| I["Approved Resolution"]
    H -->|Reject| J["Rejected Resolution"]

    I --> K["Local Shared Knowledge"]
    K --> C

    I -.-> L["Meko Knowledge Sync<br/>When Configured"]
```

### 🧠 The Four AI Agents

| Agent            | Responsibility                                                                      |
| ---------------- | ----------------------------------------------------------------------------------- |
| Customer Agent   | Understands customer queries and identifies relevant issue details.                 |
| Memory Agent     | Retrieves customer history, local shared knowledge, and available external context. |
| Resolution Agent | Generates practical support resolutions or requests missing information.            |
| Review Agent     | Evaluates response accuracy, completeness, safety, clarity, and professionalism.    |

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
5. The Review Agent evaluates the generated response.
6. A support ticket is created for review.
7. A human reviewer approves or rejects the proposed resolution.
8. Approved resolutions can be retained in local shared knowledge.
9. Relevant stored knowledge can be reused in future support interactions.

---

## ✨ Key Features

### 1. 🧠 Multi-Agent AI Collaboration

Four specialized agents work together to understand, investigate, resolve, and review customer issues.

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

\<p align="center">   \<img src="docs/screenshots/overview\.png" alt="SupportMind AI Overview Dashboard" width="100%"> \</p>

The overview dashboard provides a central view of support activity, ticket statistics, recurring issues, response-time metrics, and the four-agent network.

### 02. AI Support Chat

\<p align="center">   \<img src="docs/screenshots/ai-support-chat.png" alt="SupportMind AI Chat and Agent Workflow" width="100%"> \</p>

Interact with the coordinated AI support system and observe how the four agents contribute to a reviewed response.

### 03. Ticket Management

\<p align="center">
&#x20; \<img src="docs/screenshots/tickets.png" alt="SupportMind AI Ticket Management" width="100%">
\</p>

Review support tickets, monitor their status, and approve or reject pending AI-generated resolutions.

### 04. Analytics Dashboard

\<p align="center">   \<img src="docs/screenshots/analytics.png" alt="SupportMind AI Analytics Dashboard" width="100%"> \</p>

Monitor ticket statistics, approved resolutions, recurring issues, response-time metrics, and agent workflow status.

### 05. Workspace Settings

\<p align="center">
&#x20; \<img src="docs/screenshots/settings.png" alt="SupportMind AI Workspace Settings" width="100%">
\</p>

Manage profile information, notifications, AI response review preferences, and workspace settings.

---

## 🛠️ Technology Stack

| Category             | Technologies                       |
| -------------------- | ---------------------------------- |
| Programming Language | Python, JavaScript                 |
| Backend Framework    | FastAPI                            |
| Frontend Framework   | React                              |
| Frontend Tooling     | Vite                               |
| Agent Framework      | Google Agent Development Kit (ADK) |
| LLM Integration      | LiteLLM, OpenRouter                |
| Agent Communication  | Model Context Protocol (MCP)       |
| External Knowledge   | Meko MCP                           |
| Database             | SQLite                             |
| API Architecture     | REST API                           |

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
│   ├── requirements.txt
│   └── test files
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
│   └── screenshots/
│       ├── overview.png
│       ├── ai-support-chat.png
│       ├── tickets.png
│       ├── analytics.png
│       └── settings.png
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

The project includes testing and validation of key workflows such as:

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

## 🎬 Project Demo

\<p align="center">   \<a href="[https://youtu.be/R-caZrOiK9U](https://youtu.be/R-caZrOiK9U)">     \<img src="[https://img.youtube.com/vi/R-caZrOiK9U/maxresdefault.jpg](https://img.youtube.com/vi/R-caZrOiK9U/maxresdefault.jpg)" alt="Watch SupportMind AI Full Demo" width="90%">   \</a> \</p>

\<p align="center">   \<a href="[https://youtu.be/R-caZrOiK9U](https://youtu.be/R-caZrOiK9U)">     \<b>▶ Watch the Complete SupportMind AI Demo on YouTube\</b>   \</a> \</p>

---

## 👨‍💻 About the Developer

**Arish Islam**

Student Developer | Web Development | AI & Multi-Agent Systems

Interested in building practical AI applications, intelligent automation systems, and software products that solve real-world problems.

- GitHub: [@arish096](https://github.com/arish096)
- Project: [SupportMind AI](https://github.com/arish096/SupportMind-AI)
- Demo: [Watch on YouTube](https://youtu.be/R-caZrOiK9U)
- Email: [arishislam096@gmail.com](mailto\:arishislam096@gmail.com)

---

\<p align="center">   \<b>SupportMind AI — Never Solve It Twice.\</b>   \<br>   Built with curiosity, experimentation, and a passion for practical AI.   \<br>\<br>   ⭐ If you find this project interesting, consider starring the repository! \</p>
