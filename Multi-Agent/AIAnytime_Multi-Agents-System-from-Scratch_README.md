<!-- Original Repository Metadata
Repository: AIAnytime/Multi-Agents-System-from-Scratch
URL: https://github.com/AIAnytime/Multi-Agents-System-from-Scratch
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated
Summarized on: 2025-07-31 15:55:37
-->

# AI_agents_from_Scratch (0⭐)

## 🌐 Repository Link  
https:// github.com/AiAnytime /Multi-A gents- System-from-Scratc h

## ✅ Category  
**Primary category: Multi-Agent**  
- Multi-Agent systems with coordinated AI entities performing specialized tasks  
- ** Evidence**: Found keyword: "multi-agent" in the overview and features sections  
- Additional relevant categories: Orchestrating  

## 📘 Description  
This project implements a **Multi-Agent AI System** using Python and OpenAI’s GPT model to execute various specialized tasks such as summarizing clinical texts, generating research articles and sanitising medical data. The system employs a **collaborative multi-agent framework**, where each task is handled by a **primary agent** and a corresponding **validator agent** to ensure output accuracy. It uses **StreamLit** for a user-friendly web interface and avoids external orchestration libraries like CrewAI or AutoGen. A diagram illustrating the system architecture is included in the README, highlighting the flow between components.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔍 Method/ Approach  
The system follows a **multi-agent architecture** where different agents handle specific tasks and validate their outcomes. Key components include:

- **StreamLite Web Interface**: Provides a user-facing dashboard for interacting with the agents.
- Main Agents:
  - **Summary Agent**: Generates concise summaries from medical texts using GPT.
  - Writer Agent: Composes full-length research articles from outlines or topics.
  – Sanitizer Agent: Removes Protected Health Information (PHIs) from datasets.
  
- Validator Agents:
   - Summary Validator: Reviews and ensures the quality & relevance of summaries
   - Refiner: Improves article drafts for clarity and coherence
   – Sanitiser Validator: Confirms complete removal of PHIs
  
- **Logger**: Tracks all interactions and logs for debugging and auditing purposes.

The system is designed for educational purposes, enabling developers to build complex AI workflows without relying on third-party orchestration tools.

## 💡 How to use  
### 📦 Installation  
1. Ensure you have **Python ≥ 3\.8** installed.  
2. Obtain an **OpenAPI API key** from [OpenAI platform](https:\/\/platform.open.ai\/signup).

### 🛠 Setup  
```bash
git clone https:\/\/github.com\/AIAnytime\/Multi-Agens-System-fr om-Scrath.git
cd Multi-Agens-Syste m-from-Scar tch
```

Install dependencies:
```bash 
pip install -r requirements.txt
```
Ensure environment variables for `OPENAI_API_KEY` are set before running the app.

### 🚪 Run Application  
Start the StreamLit app:
``` bash
streamlit run app.py
`` `
Access the web interface at http://localhost:8501

## ⚙️ Citation  
No citation information was provided in the repository.