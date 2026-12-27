# 💍 AI Wedding Planner – Multi-Agent System

An AI-powered wedding planning assistant built using **LangChain, LangGraph, MCP, and multiple specialized AI agents**.

The system coordinates multiple AI agents to help users plan a wedding by finding travel options, discovering wedding venues, and generating personalized music playlists.

## 🚀 Project Overview

Planning a wedding involves multiple tasks, such as arranging travel, selecting venues, and preparing music playlists.

This project uses a **multi-agent architecture** where a central Coordinator Agent delegates tasks to specialized agents and combines their results into one comprehensive wedding plan.

## 🏗️ Architecture

```text
                    USER
                      |
                      v
              COORDINATOR AGENT
                      |
                Wedding State
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
     TRAVEL AGENT  VENUE AGENT  PLAYLIST AGENT
          |           |           |
          v           v           v
       Kiwi MCP     Tavily     SQLite DB
          |           |           |
          +-----------+-----------+
                      |
                      v
              FINAL WEDDING PLAN
```

## 🤖 AI Agents

### 1. Coordinator Agent
- Understands the user's wedding requirements.
- Extracts important information.
- Updates shared wedding state.
- Delegates tasks to specialist agents.
- Combines results into a final plan.

### 2. Travel Agent
- Searches for available flight options.
- Finds travel information between locations.
- Uses Kiwi MCP integration.

### 3. Venue Agent
- Searches for wedding venues.
- Finds venues based on destination and guest count.
- Uses Tavily for web research.

### 4. Playlist Agent
- Searches for songs based on the requested music genre.
- Retrieves song information from a database.
- Uses SQLite for structured data retrieval.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| LangChain | AI agent development |
| LangGraph | Agent state and orchestration |
| MCP | External tool integration |
| OpenAI | Language model |
| Tavily | Web search |
| SQLite | Music database |
| LangSmith | Agent tracing and debugging |

## ⚙️ Features

- Multi-agent orchestration.
- Shared state management.
- Dynamic task delegation.
- MCP-based travel tool integration.
- AI-powered venue research.
- SQL-based music recommendations.
- Retry mechanism for temporary MCP failures.
- Asynchronous agent execution.

## 📥 Installation

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd wedding-planner
```

### 2. Install dependencies

```bash
pip install -U langchain langgraph langchain-mcp-adapters langchain-community langchain-openai tavily-python python-dotenv
```

### 3. Configure environment variables

Create a `.env` file in the project directory:

```env
OPENAI_API_KEY=your_openai_api_key
TAVILY_API_KEY=your_tavily_api_key
LANGSMITH_API_KEY=your_langsmith_api_key
LANGSMITH_TRACING=true
```

Never commit your `.env` file or expose API keys publicly.

### 4. Run the notebook

Open the Jupyter notebook:

```bash
jupyter lab
```

Open the Wedding Planner notebook and execute its cells in order.

## 💡 Example Usage

**Input:**

```text
I'm from London and I'd like a wedding in Paris
for 100 guests, jazz genre.
```

**Expected workflow:**

1. Coordinator extracts the wedding requirements.
2. Wedding state is updated.
3. Travel Agent searches for flights.
4. Venue Agent researches suitable venues.
5. Playlist Agent retrieves jazz songs.
6. Coordinator combines the results.

**Expected output:**

A combined wedding planning report containing:
- Flight recommendations.
- Wedding venue suggestions.
- Jazz playlist recommendations.

*Results depend on external API availability and the connected database.*

## 🧠 Key Concepts Learned

- AI agents and tool calling.
- Multi-agent systems.
- Model Context Protocol (MCP).
- Shared state management.
- LangChain agent creation.
- LangGraph orchestration.
- Asynchronous Python.
- SQL database integration.
- Error handling and retries.

## 🔮 Future Improvements

- Add budget estimation.
- Add hotel recommendations.
- Integrate wedding photography recommendations.
- Build a React-based dashboard.
- Add user authentication.
- Save wedding plans in a database.
- Deploy as a web application.

## 👨‍💻 Author

**Jai Aakash**

B.Tech – Artificial Intelligence

Interested in Generative AI, AI Agents, and AI Product Development.

---

⭐ If you find this project interesting, consider giving the repository a star!
