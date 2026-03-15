# 📄 AI Blog Writing Agent - Project Summary

## 📑 Overview

This project serves as a comprehensive implementation of a **State-Driven AI Agent** designed for the complete lifecycle of technical content creation. By utilizing **LangGraph**, the agent manages complex state transitions between specialized nodes, ensuring a high-quality, research-backed output that mirrors the workflow of professional technical writers.

---

## 📥 Input Specifications

The agent is designed to be highly flexible with minimal initial configuration:

- **Topic (Primary)**: A detailed string describing the subject matter.
  - *Example*: `"Introduction to Transformer Architecture"`
- **As-of Date (Optional)**: ISO format (YYYY-MM-DD) used to anchor research recency.
  - *Default*: Current system date.

---

## 📤 Output Artifacts

Upon successful execution, the agent produces:

1. **Markdown Document**: A sanitized, formatted `{blog_title}.md` file.
2. **Visual Content**: A `images/` directory containing diagrams generated specifically for the content.
3. **Execution State**: A rich JSON-like object containing all research evidence, planned tasks, and intermediate models.

---

## 🏗️ Detailed Architecture

The system follows a modular "Plan-Execute-Review" pattern:

- **Router**: Analyzes intent and determines the research depth (`closed_book` vs. `open_book`).
- **Research**: Synthesizes real-time data using Tavily, focusing on authoritative sources.
- **Orchestrator**: Defines a target-driven plan (5-9 sections) with specific word count constraints.
- **Workers**: Execute writing tasks in parallel, ensuring consistent tone and cross-section coherence.
- **Reducer**: Performs final content fusion, image placement, and file persistence.

---

## ⚡ Execution Modes

| Mode | Threshold | Description |
| :--- | :--- | :--- |
| **Closed Book** | Evergreen | Relies solely on LLM internal knowledge for static technical truths. |
| **Hybrid** | Evolving | Combines internal knowledge with targeted lookups for latest tooling/versions. |
| **Open Book** | News/Roundup | High-frequency research with a focus on news recency (last 7 days). |

---

## 🛠️ Tech Stack

> [!NOTE]
> The project is optimized for performance and modularity.

- **Orchestration**: LangGraph
- **LLM Context**: LangChain / OpenAI GPT Models
- **Search Engine**: Tavily API
- **Visuals**: Google Gemini (Image Gen)
- **Validation**: Pydantic v2

---

## 📦 File manifest

- `run_blog_agent.py`: Principal entry point for CLI and API usage.
- `blog_writing_agent_complete.ipynb`: Educational walkthrough of the entire logic.
- `PROJECT_SUMMARY.md`: This technical specification.
- `README.md`: Project landing page.

---

## 👤 Author Information

**Author**: Yash Parmar  
**GitHub**: [Yashparmar1125](https://github.com/Yashparmar1125)

---

<p align="center"><i>System Version: 1.0.0 | Last Documentation Audit: 2026-03-16</i></p>
