# Agentic Deep Research

[cite_start]The **Agentic Deep Research** system is a sophisticated multi-agent pipeline designed to perform autonomous, high-quality web research, synthesis, and reporting. It leverages a team of specialized agents to transform a simple query into a comprehensive, 1000+ word markdown report delivered via email.

---

## 🚀 Overview

This system operates as a coordinated research firm, where a **Research Manager** orchestrates the workflow across several distinct AI personas:

1.  **Planner Agent**: Analyzes the initial query to develop a strategic research plan consisting of 5 targeted web searches.
2.  **Search Agent**: Executes the web searches and produces concise, "fluff-free" summaries (under 300 words) of the findings.
3.  **Writer Agent**: Synthesizes all gathered data into a structured, lengthy markdown report with a short summary and suggested follow-up questions.
4.  **Email Agent**: Converts the final markdown report into a polished HTML email and sends it to the recipient using SendGrid.

---

## 🛠 Project Structure

* **`deep_research.py`**: The UI layer built with **Gradio**, providing a web interface for users to submit research topics.
* **`research_manager.py`**: The "brain" of the system that manages the asynchronous execution of tasks and state transitions.
* **`planner_agent.py`**, **`search_agent.py`**, **`writer_agent.py`**: Individual agent definitions containing specific system instructions and tool configurations.
* **`email_agent.py`**: Integration for the SendGrid API to handle automated reporting.
* **`pyproject.toml` / `requirements.txt`**: Comprehensive list of dependencies including OpenAI, LangChain, and AutoGen.

---

## ⚙️ Installation

1.  **Clone the repository**:
    ```bash
    git clone <repository-url>
    cd agentic-deep-research
    ```

2.  **Install dependencies**:
    This project requires Python 3.12+.
    ```bash
    pip install -r requirements.txt
    ```

3.  **Environment Setup**:
    Create a `.env` file in the root directory and add your API keys:
    ```env
    OPENAI_API_KEY=your_openai_key
    SENDGRID_API_KEY=your_sendgrid_key
    ```

---

## 🏃 Usage

To launch the research interface, run:

```bash
python deep_research.py
```

## Workflow Process
* **Input:** Enter a topic into the Gradio text box.
* **Planning:** The PlannerAgent breaks the query into five distinct search items.
* **Execution:** The SearchAgent crawls the web in parallel to gather information.
* **Synthesis:** The WriterAgent compiles the results into a detailed 5-10 page report.
* **Delivery:** The EmailAgent formats the report and sends it to the configured email address.

---

## 🧠 Key Feature: Parallel Research
The ResearchManager utilizes asyncio.as_completed to perform all planned web searches simultaneously. This ensures that even complex research tasks are completed rapidly by leveraging the speed of concurrent network requests and LLM processing.

---

## ⚠️ Requirements
* Python: >= 3.12 
* OpenAI API: For gpt-4o-mini model access 
* SendGrid Account: For automated email delivery functionality
* Gradio: For the web-based user interface
