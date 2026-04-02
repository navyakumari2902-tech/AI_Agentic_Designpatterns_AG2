# AI Agentic Design Patterns with AG2 (AutoGen)

This repository serves as a comprehensive learning resource for exploring **Agentic Design Patterns** using **AutoGen (AG2)**, a framework for building multi-agent systems. It contains practical implementations of various agent-based workflows, demonstrating how autonomous agents can collaborate to solve complex tasks. The examples are designed to illustrate key concepts in AI agent orchestration, conversation management, and task automation.

This is a **learning repository** and a direct replication of coursework materials from an AI Agentic Design Patterns course. It is intended for educational purposes, allowing users to understand and experiment with multi-agent systems in a hands-on manner.

## Table of Contents

- [Overview](#overview)
- [Key Concepts](#key-concepts)
- [Modules and Notebooks](#modules-and-notebooks)
- [Use Cases](#use-cases)
- [Why Use Agentic Design Patterns?](#why-use-agentic-design-patterns)
- [Repository Structure](#repository-structure)
- [Installation and Requirements](#installation-and-requirements)
- [AutoGen Version Notes](#autogen-version-notes)
- [Running the Examples](#running-the-examples)
- [Learning Objectives](#learning-objectives)
- [Contributing](#contributing)
- [License](#license)

## Overview

Agentic Design Patterns involve designing systems where multiple AI agents interact autonomously to achieve goals. This repository uses **AutoGen (AG2)**, an open-source framework that simplifies the creation of conversational agents capable of code execution, planning, and collaboration.

The code demonstrates patterns such as:
- **Sequential Chats**: Agents performing tasks in a linear sequence.
- **Group Chats**: Multi-agent conversations with defined roles and transitions.
- **Reflection and Writing**: Agents generating content through iterative feedback.
- **Coding and Analysis**: Agents writing and executing code for data analysis.

Each notebook showcases a different scenario, from generating stock reports to simulating stand-up comedy routines, highlighting the versatility of agentic systems.

## Key Concepts

- **Agents**: Autonomous entities with specific roles (e.g., Planner, Engineer, Writer).
- **Conversations**: Interactions between agents to complete tasks.
- **Code Execution**: Agents can write and run Python code dynamically.
- **Feedback Loops**: Human-in-the-loop refinement for outputs.
- **Orchestration**: Managing agent interactions via managers or group chats.

## Modules and Notebooks

This repository includes several Jupyter notebooks, each implementing a unique agentic workflow:

1. **`stock_report_generation.ipynb`**
   - **Description**: Demonstrates a multi-agent system for generating a blog post on stock price performance. Agents include a Planner (to outline data needs), Engineer (to write code for data retrieval), Executor (to run the code), Writer (to compose the report), and Admin (for user feedback).
   - **Key Features**: Group chat with allowed speaker transitions, code execution for financial data analysis using libraries like yfinance or similar.
   - **Outcome**: Produces a markdown-formatted blog post based on real-time data.

2. **`sequentialchats_customeronboarding.ipynb`**
   - **Description**: Illustrates sequential agent interactions for customer onboarding processes. Agents handle steps like data collection, verification, and welcome messaging.
   - **Key Features**: Linear conversation flow, task delegation, and error handling.
   - **Outcome**: Simulates a complete onboarding workflow.

3. **`Reflection_and_Blogpost_Writing.ipynb`**
   - **Description**: Focuses on reflective agents that generate and refine blog posts. Agents engage in self-reflection to improve content quality.
   - **Key Features**: Iterative writing process, feedback integration, and content refinement.
   - **Outcome**: High-quality, reflective blog posts on given topics.

4. **`Multi_agent_conversation_standup_comedy.ipynb`**
   - **Description**: Agents collaborate to create stand-up comedy routines through conversational exchanges.
   - **Key Features**: Creative collaboration, humor generation, and multi-turn dialogues.
   - **Outcome**: Generates humorous scripts or routines.

5. **`conversational_chess.ipynb`**
   - **Description**: Agents simulate a chess game through conversation, making moves and strategizing.
   - **Key Features**: Game logic implementation via code, strategic planning, and turn-based interactions.
   - **Outcome**: A playable or simulated chess match.

6. **`Coding_and_Financial_Analysis.ipynb`**
   - **Description**: Agents perform coding tasks for financial data analysis, such as trend analysis or forecasting.
   - **Key Features**: Code generation for data processing, visualization, and reporting.
   - **Outcome**: Analytical reports with charts and insights.

Each notebook is self-contained, with setup cells for configuration and execution cells for running the agent workflows.

## Use Cases

Agentic design patterns are applicable in various domains:

- **Content Generation**: Automated writing, blogging, and creative content creation (e.g., stock reports, comedy scripts).
- **Data Analysis**: Collaborative data processing, where agents plan, code, execute, and interpret results.
- **Customer Service**: Onboarding, support automation, and personalized interactions.
- **Education and Simulation**: Teaching AI concepts, simulating games like chess, or role-playing scenarios.
- **Research and Prototyping**: Rapid prototyping of AI systems, testing hypotheses through agent interactions.
- **Business Automation**: Workflow automation in finance, marketing, and operations.

These patterns enable scalable, intelligent systems that can adapt to complex, multi-step tasks.

## Why Use Agentic Design Patterns?

- **Autonomy and Collaboration**: Agents work independently yet coordinate effectively, reducing manual intervention.
- **Scalability**: Handle complex tasks by dividing them into specialized roles.
- **Error Handling and Adaptation**: Agents can retry, workaround failures, and incorporate feedback.
- **Efficiency**: Automate repetitive or intricate processes, freeing human experts for higher-level decisions.
- **Innovation**: Enable creative problem-solving through multi-perspective interactions.
- **Learning and Experimentation**: Ideal for educational settings to understand AI orchestration.

Compared to single-agent systems, multi-agent setups provide robustness, modularity, and richer outputs.

## Repository Structure

```
AI_Agentic_Designpatterns_AG2/
├── README.md                           # This file
├── stock_report_generation.ipynb       # Stock analysis and blogging
├── sequentialchats_customeronboarding.ipynb  # Customer onboarding workflow
├── Reflection_and_Blogpost_Writing.ipynb     # Reflective writing agents
├── Multi_agent_conversation_standup_comedy.ipynb  # Comedy script generation
├── conversational_chess.ipynb          # Chess game simulation
├── Coding_and_Financial_Analysis.ipynb # Financial coding and analysis
├── .venv/                              # Virtual environment (if present)
└── coding/                             # Working directory for code execution (created by agents)
```

- **Notebooks**: Core implementations in Jupyter format for interactive execution.
- **Virtual Environment**: Recommended for dependency management.
- **Coding Directory**: Used by executors for running generated code.

## Installation and Requirements

1. **Prerequisites**:
   - Python 3.8+
   - Jupyter Notebook or JupyterLab
   - Git (for cloning the repo)

2. **Clone the Repository**:
   ```bash
   git clone <repository-url>
   cd AI_Agentic_Designpatterns_AG2
   ```

3. **Set Up Virtual Environment**:
   ```bash
   python -m venv .venv
   # Activate on Windows
   .venv\Scripts\activate
   # On macOS/Linux: source .venv/bin/activate
   ```

4. **Install Dependencies**:
   ```bash
   pip install autogen pyautogen  # AutoGen framework
   pip install jupyter            # For notebooks
   pip install yfinance pandas matplotlib  # For financial analysis (if needed)
   # Additional packages may be required based on specific notebooks
   ```

5. **Configure API Keys**:
   - For OpenAI models (e.g., GPT-4), set your API key:
     ```bash
     export OPENAI_API_KEY='your-api-key-here'
     ```
   - Update `llm_config` in notebooks accordingly.

## AutoGen Version Notes

This repository uses **AutoGen (AG2)**, which is the successor to the original AutoGen library. Key points regarding versions:

- **Version Clashes**: The original AutoGen has been deprecated in favor of pyautogen (AG2). If you encounter issues, ensure you're using the latest AG2 version (`pip install pyautogen`). Older code may reference `autogen` instead of `pyautogen`.
- **Migration**: AG2 introduces improvements like better conversation management and agent orchestration. Some API changes exist (e.g., `ConversableAgent` vs. older classes), so verify compatibility.
- **Common Issues**: If notebooks fail due to import errors, update to AG2 and adjust imports (e.g., `import autogen` may need to be `from autogen import ...`).
- **Recommendation**: Use AG2 for new projects. For legacy support, check the AutoGen documentation for migration guides.

If you experience version conflicts, consider creating a fresh environment and reinstalling dependencies.

## Running the Examples

1. Activate the virtual environment.
2. Launch Jupyter:
   ```bash
   jupyter notebook
   ```
3. Open any notebook and run cells sequentially.
4. For interactive agents (e.g., with human input), follow prompts in the notebook.

Note: Some notebooks may require internet access for data fetching or API calls.

## Learning Objectives

As a learning repository replicating coursework:
- Understand multi-agent system design.
- Implement conversational agents with AutoGen.
- Explore design patterns for task decomposition and collaboration.
- Gain hands-on experience with code execution in agent workflows.
- Learn to handle feedback loops and iterative refinement.

This repo is not production-ready but serves as a foundation for further experimentation.

## Contributing

This is an educational repository. Contributions are welcome for improvements, additional examples, or bug fixes. Please:
- Fork the repo.
- Create a feature branch.
- Submit a pull request with detailed descriptions.

## License

This project is for educational purposes. Refer to the course materials for licensing details. No commercial use intended.

---

For questions or issues, refer to the AutoGen documentation or course resources.