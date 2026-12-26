<img width="1920" height="930" alt="Screenshot (35)" src="https://github.com/user-attachments/assets/147f3734-8b3f-400c-b830-515614027ac2" />
# ⚡ CodeCatalyst – Multi-Agent AI Repository Modernizer

[![Live Demo](https://img.shields.io/badge/Live_Demo-https://code--catalyst--loqv.onrender.com-blue)](https://code-catalyst-loqv.onrender.com)
[![GitHub](https://img.shields.io/badge/GitHub-samrasdra--cmyk/code--catalyst-black)](https://github.com/samrasdra-cmyk/code-catalyst)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue)](https://www.python.org/)
[![Node.js](https://img.shields.io/badge/Node.js-18%2B-green)](https://nodejs.org/)
[![LangGraph](https://img.shields.io/badge/LangGraph-0.2.28-purple)](https://langchain-ai.github.io/langgraph/)
[![Groq](https://img.shields.io/badge/Groq-Llama--3.1--70B-orange)](https://console.groq.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 📖 Overview

**CodeCatalyst** is a production-grade, multi-agent AI system that **automatically analyzes GitHub repositories, detects security vulnerabilities, and migrates legacy code** (JavaScript → TypeScript, Python 2 → 3) using a **LangGraph orchestration** with real-time streaming.

Built with a **zero-cost architecture** using open-source tools and Groq's free LLM tier, it demonstrates advanced AI engineering patterns including agentic workflows, RAG (Retrieval-Augmented Generation), and asynchronous microservices.

> 🔥 **Live Demo:** [https://code-catalyst-loqv.onrender.com](https://code-catalyst-loqv.onrender.com)

---

## 🎯 Why CodeCatalyst?

| Problem | Solution |
| :--- | :--- |
| Developers spend **hours** manually migrating legacy codebases | Automates the entire migration pipeline |
| Security vulnerabilities are hard to detect at scale | AI-powered security auditing with RAG |
| Migration often introduces new bugs | **Critic agent** validates and loops back until code passes |
| No transparency into AI decision-making | **Real-time WebSocket streaming** shows every agent's reasoning |

---
<img width="1920" height="950" alt="Screenshot (43)" src="https://github.com/user-attachments/assets/a374acb4-b189-4602-a0de-d560ae90a18a" />

## 🏗️ System Architecture

```mermaid
graph TD
    UI[React Frontend] -->|Paste GitHub URL| API[Node.js Express API]
    API -->|Submit Job| QUEUE[RabbitMQ]
    QUEUE -->|Consume Task| WORKER[Python Worker]
    WORKER -->|LangGraph StateGraph| SUP[Supervisor Agent]
    SUP -->|Route| PL[Planner Agent]
    PL -->|File Tree & Dependencies| SEC[Security Agent]
    SEC -->|RAG Query| CHROMA[ChromaDB / Mock RAG]
    SEC -->|Send Code| REF[Refactor Agent]
    REF -->|Rewrite using Groq/AST| CRIT[Critic Agent]
    CRIT -->|Linter Failed?| REF
    CRIT -->|Passed| DONE[Output Refactored Code]
    WORKER -->|Socket.IO Events| API
    API -->|Live Logs| UI
```

---

## 🤖 The 5 Specialized Agents

| Agent | Role | Technology |
| :--- | :--- | :--- |
| **Supervisor** | Routes tasks and orchestrates the pipeline | Groq/Llama-3.1-70B |
| **Planner** | Maps dependencies and analyzes file structure | Python AST, `package.json` parser |
| **Security** | Detects vulnerabilities via RAG + pattern matching | ChromaDB, CVE database |
| **Refactor** | Rewrites code to modern standards | Groq + AST fallback |
| **Critic** | Validates code quality with correction loops | Pylint/ESLint + AST validation |

---

## ✨ Features

### 🧠 **Intelligent Agent Orchestration**
- 5 specialized LangGraph agents with a **Critic-led correction loop**
- Dynamic routing based on code analysis progress
- Up to 3 retry loops for code quality assurance

### 🔒 **Self-Populating RAG Pipeline**
- Automatically indexes codebases at function/class granularity
- Semantic search for 10,000+ CVE vulnerability patterns
- **Fallback mechanisms** if ChromaDB or Groq API is unavailable

### 📡 **Real-Time Streaming**
- WebSocket (Socket.IO) streaming of agent reasoning
- Live terminal-style logs in the browser
- Transparency into every step of the AI decision-making

### 🐇 **Async Microservices Architecture**
- RabbitMQ decouples the Node.js API from Python workers
- Non-blocking, scalable job processing
- Graceful fallback for API rate limits

### 💰 **100% Free Stack**
- ChromaDB (local vector database)
- Groq Llama-3.1-70B (free API tier)
- All open-source tools – no hidden cloud costs

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Frontend** | React, Tailwind CSS, Socket.IO Client |
| **Backend API** | Node.js, Express, Socket.IO |
| **Message Broker** | RabbitMQ (CloudAMQP) |
| **AI Orchestration** | LangGraph (Python) |
| **LLM** | Groq (Llama-3.1-70B) |
| **Vector DB** | ChromaDB / Mock RAG |
| **Code Parsing** | Python AST, Regex |
| **Containerization** | Docker |
| **Deployment** | Render |

---

## 📋 Prerequisites

- **Python 3.10+**
- **Node.js 18+** & npm
- **RabbitMQ** (or CloudAMQP free tier)
- **Groq API Key** – [Get it free here](https://console.groq.com)

---

## 🚀 Quick Start

### 1. Clone the Repository

```bash
git clone https://github.com/samrasdra-cmyk/code-catalyst.git
cd code-catalyst
```

### 2. Install Dependencies

**Backend (Node.js):**
```bash
cd backend
npm install
```

**Frontend (React):**
```bash
cd ../frontend
npm install
```

**Worker (Python):**
```bash
cd ../worker
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file in the `worker/` folder:

```env
GROQ_API_KEY=your_groq_api_key_here
RABBITMQ_URL=amqps://user:pass@your-rabbitmq-host/instance
```

### 4. Start the Infrastructure

**With Docker (recommended):**
```bash
docker compose up -d
```

**Without Docker (Windows native):**
```bash
# Start RabbitMQ (Admin PowerShell)
net start RabbitMQ
```

### 5. Launch the Application

Open **3 separate terminals**:

| Terminal | Command |
| :--- | :--- |
| **Backend** | `cd backend && node src/app.js` |
| **Worker** | `cd worker && python main.py` |
| **Frontend** | `cd frontend && npm start` |

Visit **`http://localhost:3000`** – paste a GitHub repo URL and watch the agents work! 🎬

---

## 🐳 Docker Deployment

### Build and Run Locally

```bash
# Build the image
docker build -t codecatalyst .

# Run the container
docker run -d -p 5000:5000 -e GROQ_API_KEY="your_key" --name codecatalyst-app codecatalyst

# View logs
docker logs -f codecatalyst-app
```

### Deploy to Render

1. Push your code to GitHub.
2. Go to [render.com](https://render.com) and sign up.
3. Click **"New +"** → **"Blueprint"**.
4. Connect your GitHub repository.
5. Render will detect `render.yaml`.
6. Add environment variables:
   - `GROQ_API_KEY`
   - `RABBITMQ_URL` (from CloudAMQP)
7. Click **"Apply"**.

---

## 🧠 How the Pipeline Works

### 1. User Submits GitHub URL
- Frontend sends the URL to the backend via Socket.IO

### 2. Supervisor Agent Routes the Task
- Analyzes the user's request
- Decides which agent to call next

### 3. Planner Agent Analyzes the Repo
- Clones the repository
- Maps dependencies and file structure
- Returns file list to the Supervisor

### 4. Security Agent Audits the Code
- Uses ChromaDB RAG to detect vulnerabilities
- Queries CVE patterns via semantic search
- Returns vulnerability report

### 5. Refactor Agent Modernizes the Code
- Uses Groq/Llama-3.1-70B to rewrite code
- Falls back to AST transformations if Groq is unavailable

### 6. Critic Agent Validates the Output
- Runs linters (Pylint/ESLint) on the refactored code
- If it fails, loops back to Refactor (up to 3 times)
- If it passes, the pipeline ends

### 7. Results Streamed to the Frontend
- `job_complete` event stops the spinner
- Refactored code and logs displayed

---

## 📁 Project Structure

```
code-catalyst/
├── backend/
│   ├── src/
│   │   ├── app.js          # Express server + Socket.IO
│   │   ├── socket.js       # WebSocket configuration
│   │   ├── queue/          # RabbitMQ producer
│   │   └── routes/         # API endpoints
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── App.js
│   │   ├── components/     # RepoInput, LogStream
│   │   └── socket.js
│   └── package.json
├── worker/
│   ├── main.py             # RabbitMQ consumer
│   ├── agents/             # 5 specialized LangGraph agents
│   ├── core/               # StateGraph & state management
│   ├── rag/                # ChromaDB client & indexer
│   ├── parsers/            # AST analyzers (Python/JS)
│   └── requirements.txt
├── Dockerfile
├── render.yaml
└── README.md
```

---

## 🐞 Troubleshooting

| Issue | Solution |
| :--- | :--- |
| **`ECONNREFUSED` RabbitMQ** | Start RabbitMQ with `net start RabbitMQ` (Admin) or use CloudAMQP |
| **Frontend shows "Could not reach backend gateway"** | Update `frontend/src/socket.js` to use `window.location.origin` in production |
| **Worker fails with syntax error** | Ensure all `try:` blocks have matching `except` or `finally` |
| **Pipeline completes but spinner keeps spinning** | Move `job_complete` emit *before* `index_repo()` in `main.py` |
| **ChromaDB OOM / slow indexing** | Add `MAX_FILES_TO_INDEX = 40` in `indexer.py` |
| **Groq API key exposed** | Revoke at [console.groq.com](https://console.groq.com) and generate a new key |

---

## 🔑 Environment Variables

| Variable | Where | Purpose |
| :--- | :--- | :--- |
| `GROQ_API_KEY` | Worker | LLM API key for Supervisor, Refactor, Critic agents |
| `RABBITMQ_URL` | Backend + Worker | RabbitMQ connection string |
| `NODE_ENV` | Backend | `production` or `development` |
| `FRONTEND_ORIGIN` | Backend | CORS allowed origin |
| `REACT_APP_SOCKET_URL` | Frontend | Socket.IO URL (optional) |

---

## 🧪 Testing

### Test the Backend Health Endpoint
```bash
curl https://code-catalyst-loqv.onrender.com/health
# Expected: {"status":"ok"}
```

### Test Locally with a Sample Repo
1. Open `http://localhost:3000`
2. Paste `https://github.com/facebook/react`
3. Select "Convert JavaScript to TypeScript"
4. Click "Launch Multi-Agent Pipeline"
5. Watch the agents work in real-time!

---

## 🤝 Contributing

Pull requests are welcome! If you'd like to add support for a new language (Rust, Go, etc.) or improve the security RAG pipeline, feel free to open an issue first.

### Development Setup

```bash
# Fork and clone the repo
git clone https://github.com/your-username/code-catalyst.git
cd code-catalyst

# Create a virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r worker/requirements.txt
cd backend && npm install
cd ../frontend && npm install

# Run the full stack
# (Open 3 terminals as shown in Quick Start)
```

---

## 📜 License

This project is licensed under the **MIT License**. See [LICENSE](LICENSE) for details.

---

## 🙏 Acknowledgements

- [LangGraph](https://langchain-ai.github.io/langgraph/) – Agent orchestration framework
- [Groq](https://groq.com) – Free, fast LLM inference
- [RabbitMQ](https://rabbitmq.com) – Reliable message queuing
- [ChromaDB](https://www.trychroma.com/) – Local vector database
- [Render](https://render.com) – Easy cloud deployment

---

## 📞 Contact

**Samra Safdar**
- 📧 samrasdra@email.com
- 🔗 [LinkedIn](https://linkedin.com/in/samra-safdar-16833b30b)
- 🐙 [GitHub](https://github.com/samrasdra-cmyk)

---

**Made with ❤️ by Samra Safdar** – *If this project helped you, please give it a ⭐ on GitHub!*

---

## 🎯 What Makes This Project Stand Out

| Feature | Why It's Impressive |
| :--- | :--- |
| **Multi-Agent Orchestration** | 5 specialized agents working together with correction loops |
| **RAG Pipeline** | Self-populating vector DB for security auditing |
| **Zero-Cost Architecture** | All open-source, no cloud costs |
| **Real-Time Streaming** | Full transparency into AI decision-making |
| **Async Microservices** | RabbitMQ decoupling for scalability |
| **Graceful Fallbacks** | Works even when APIs fail |
| **Production Deployment** | Live on Render with Docker |

---

**Star ⭐ this repo if you found it useful!**
