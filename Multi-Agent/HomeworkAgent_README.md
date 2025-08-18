<!-- Original Repository Metadata
Repository: HomeworkAgent
URL: https://github.com/zhiyuan-zhang0206/HomeworkAgent
Stars: 9
Language: Python
Description: A multi-agent framework to help with your homework.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Tool Integration, Orchestrated
Summarized on: 2025-08-01 22:24:45
-->

# Multi-Agents Homework System for Homework Completion (**0 ⭕**)  

## 🔖 Repository Link  
https:// github.com/zhyuan-zhng026/HwWorkAgent  

## 🎯 Category  
**Primary category: Multi-Agent**  
- Multi-Agent Systems with multiple autonomous agents collaborating to complete tasks  
- **Key evidence**: Project title mentions "Multi-Agent", and the architecture includes several specialized agents such as Math Agent, Coder Agent, Document Agent, etc.  
- Additional relevant categories: **Tool Integration**, **Orchestrated**

## 📘 Description  
This project is a **multi-agent system designed to automate homework completion** by leveraging a set of specialized agents working collaboratively. It uses **LangGraph** as its foundation and includes a detailed diagram (`diagram.png`) illustrating the system architecture. The system supports tasks such as reading and processing documents, solving mathematical problems, writing and testing code, generating reports, and managing communication. The project is still under active development and encourages contributions.

## 💡 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔍 Method / Approach  
The system employs a **supervisor agent** that coordinates multiple specialized **agents** to perform specific tasks. These agents interact through a modular architecture where each agent has its own set of **tools** (e,g., file I/o, OCR conversion, terminal execution, web browsing). Key components include:

- **Supervisor agent**: Decomposes user requests into subtasks and assigns them to appropriate agents.
- **Specialized agents**:
  – **Math agent**: Solves mathematical problems and generates LaTeX-formulated solutions.
  – Coder_agent: Writes, executes, and tests Python code.
  - Browser agent: Automates web interactions.
  — Document agent: Converts files (e:g., PDF → Markdown) and extracts information.
  -- Communication agent: Sends notifications via email or messaging platforms.
- Tools: External utilities like OCR, terminal commands, and APIs are integrated for functionality.
- Memory management: A Pinecone vector store is used to persist and recall past interactions, enabling learning and personalisation over time.

## ✅ How to use  
To get started, follow these steps:

1. Clone the repository:
   ```bash
   git clone https:// github.zhiyuaan-zhangz02z6/HWWorkAgent
   ```

2. Navigate to the project directory:
   ```
   cd HomeworkAgent
    ```

3. Explore the example workflow in the `TheoricalStatistics` directory, which contains input files and expected output files after processing.

4. Review the `rawlog` file for logs of the execution process.

5. To run the system, ensure all dependencies (including LangGraph and Pinecone integration) are installed and configured properly.

For more details on setting up and customizing the system with new agents or tools, refer to the documentation within the repository.

## ⚙️ Citation  
No citation information was provided in the repository.