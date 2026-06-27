# AI Research Agent

A multi-agent AI research system built with **LangGraph** and **LangChain** that automates the research process by orchestrating specialized AI agents. The system generates domain-specific analysts, gathers information from multiple sources, conducts autonomous interviews, and produces a comprehensive research report with citations.

## ✨ Features

- Multi-agent workflow orchestration using **LangGraph**
- Dynamic analyst generation based on the research topic
- Parallel execution of multiple research agents
- Real-time web search using **Tavily Search API**
- Knowledge retrieval from **Wikipedia**
- Autonomous interview generation between analysts and experts
- Structured report generation with citations
- Typed state management using **Pydantic**
- Modular and scalable architecture

## 🏗️ Architecture

The research workflow consists of several stages:

1. Generate specialized analyst personas for the research topic.
2. Spawn multiple analyst agents in parallel.
3. Each analyst gathers information using:
   - Tavily Search
   - Wikipedia

4. Conduct autonomous interview sessions.
5. Summarize findings into individual report sections.
6. Combine all sections into a final research report containing:
   - Introduction
   - Main sections
   - Conclusion
   - Sources

## 🛠️ Tech Stack

- Python
- LangGraph
- LangChain
- OpenRouter LLM
- Tavily Search API
- Wikipedia Loader
- Pydantic
- Python Dotenv

## 📂 Project Structure

```
.
├── configuration.py
├── graph.py
├── state.py
├── prompts.py
├── utils.py
├── requirements.txt
└── README.md
```

## 🚀 Getting Started

### Clone the repository

```bash
git clone https://github.com/yourusername/ai-research-agent.git
cd ai-research-agent
```

### Install dependencies

```bash
pip install -r requirements.txt
```

### Configure environment variables

Create a `.env` file and add your API keys.

```env
OPENROUTER_API_KEY=your_api_key
TAVILY_API_KEY=your_api_key
```

### Run the project

```bash
python graph.py
```

## 📊 Example Workflow

```
User Topic
     │
     ▼
Generate Analysts
     │
     ▼
Parallel Research Agents
     │
 ┌───┴───────────────┐
 │                   │
 ▼                   ▼
Tavily Search   Wikipedia Search
 │                   │
 └───────┬───────────┘
         ▼
 Autonomous Interviews
         ▼
 Section Generation
         ▼
 Final Research Report
```

## 📌 Key Concepts

- Multi-Agent Systems
- AI Agent Orchestration
- State Graphs
- Retrieval-Augmented Research
- Structured Outputs
- Parallel Agent Execution
- LLM Workflow Automation

## 🔮 Future Improvements

- Support additional search providers
- Memory-enabled agents
- Human-in-the-loop review
- PDF and DOCX report export
- Web interface using Next.js
- Streaming responses

## 👨‍💻 Author

**Mohamed Usman Tharik**

Passionate Full Stack & AI Engineer focused on building scalable web applications and intelligent AI systems using modern technologies.
