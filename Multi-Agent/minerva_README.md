<!-- Original Repository Metadata
Repository: minerva
URL: https://github.com/dcarpintero/minerva
Stars: 10
Language: Python
Description: Multi-Agent LLM System for Digital Scam Protection
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning
Summarized on: 2025-08-01 21:27:39
-->

# minerve (0 stars)

## 🌐 Repository Link  
https:// github.com/dc carpintero /minerva  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple specialized AI entities collaborating to achieve a shared objective  
- ** Evidence:** Found keywords including "multi-agent", "AutoGen framework", and "cooperative team of agents"  
- Additional relevant categories: **Planning & Reasonning**  
  - The system involves structured dialogue between agents, decision-making processes, and task coordination  

## ✍️ Description  
MINERVA is a **multi-agent system** designed to detect and prevent digital scams using a combination of **Large Language Models (LLMs)** and **specialized agents**. It employs a **team of seven agents**, each responsible for a unique aspect of scam analysis, such as **optical character recognition (OCR), link verification**, and **content analysis**. The architecture uses the **AutoGen** framework to coordinate agent interactions in **round-robin** fashion. The project includes a **hierarchical scam taxonomy** for generating synthetic datasets and evaluates performance against a prompt-based baseline. An **architecture diagram** is included to illustrate the system design.

## 📘 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or documentation.

## 🔧 Method/ Approach  
The system utilizes a **Multi-Agent Architecture** built on **AutoGEn v0\.4\.0**, with seven specialized **LLM-powered agents** working collaboratively:  
- OCR Agent: Extracts text using **pytesseract** or **LLMVision**  
− Link Checker: Verifies URLs via **Google SafeBrowing API**  
– Content Analyst: Detects scam patterns in extracted text  
– Decision Maker: Synthesizes inputs for final determination  
– Summarizer: Generates a summary for the user  
– Language Translation Specialist: Translates results into the user’s preferred language  
– Data Storage Agent: Stores outputs in a **SQLite database**

Agents communicate via a **publish-subscribe model**, sharing findings in a common thread. The **system processes multimodal input** (e.g., screenshots of communications) and provides **comprehensive scam detection** with **confidence levels** and **detailed reports**.

## 💡 How to use  
1. **Install dependencies**:  
   ```bash
   pip install autogen==0.5.0 pytesseract google-api-python-client sqlite3
   ```

2. **Run the Gradio interface**:  
```bash
python app.py 
```

3. **Upload a screenshot**:  
Use the GrADIO UI to upload a screenshot containing potential scam content. The agents will analyze the image and provide a **scam detection report**.

4. **Customize agent behavior**:  
Modify agent configurations in `[./config/agents.yaml`](./config.agents.yaml) to adjust roles, responsibilities, or interaction rules.

## ⚙️ Citation  
No citation information or academic attribution details were provided in the repository.