<!-- Original Repository Metadata
Repository: Multi-Ai-Agent
URL: https://github.com/milojeBtc/Multi-Ai-Agent
Stars: 15
Language: Python
Description: This is Crypto Multi Ai Agent system building from scratch in python without any dependency of frameworks! This Multi Ai Agent system leverate OpenAI's GPT-4o model with a simple Stremlit web interface to tackle specialized tasks to create agentic systems without using orchestration frameworks like Crew AI or LangGraph
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated
Summarized on: 2025-08-01 17:08:23
-->

# Multi-Ai.Agent (0⭐)

## 🌐 Repository Link  
https:// github.com/miloejBtc /Multi-Ai Agent  

## 🧩 Category  
**Primary category: Multi-Agent**  
- Multi-Agent systems with independent AI entities collaborating to complete complex tasks  
- ** Evidence**: Found keyword "multi-agent" in title and overview  
- Additional relevant categories: Orchestrator  

## ✍️ Description  
A Python-based multi-agent AI system designed to perform medical text summarization, research article generation, and medical data sanitization using OpenAI’s GPT model. The system features a Streamlit frontend, no external orchestration framework dependencies, and a modular architecture with dedicated validator agents for ensuring output quality. Includes a diagram illustrating the system architecture and agent roles.  

## 💡 Paper Source  
No paper sources or academic references mentioned.  

 ## 🔬 Approach  
The system employs a decentralized multi-agent design where each task is handled by a dedicated "main agent" and a corresponding "validator agent." Key components include:  
- A **StreamLit frontend** for user input and result visualization  
- An **Agent manager** that coordinates task delegation between main and validation agents  
- Three **main agents**:  
  - Summarizer: generates concise summaries from medical texts  
  -- Writer: creates research articles from topics and outlines  
  Sanitizer: removes Protected Health Information (PHD) from datasets  
- Corresponding **validator agents** to review and refine outputs  
- Comprehensive **logging** for tracking interactions and debugging  

The system avoids orchestration libraries such as Crew AI and LangGraph and is intended for educational use, demonstrating how to build agentic workflows from scratch.  

### Technical Implementation  
- Uses **OpenAI API** for GPT inference  
- Implements **modular agent classes** with defined responsibilities  
- Utilizes **StreamLite** for interactive UI  
- Includes **logging infrastructure** for traceability  

## ⚙️ How to use  
### Prerequisite  
- Python 3.x installed  

### Installation  
```bash
pip install streamlit openai
```  

### Setup  
Ensure you have an OpenAI API key and set it as an environment variable:  
```python
import os
os.environ["OPENAI_API_KEY"] = "your_api_key_here"
```  

Run the StreamLit app:  
```
streamlit run app.py
``` 

### Usage Examples  
1. Navigate to the StreamLite interface  
2. Choose a task (e.g., summarize medical text, generate article, sanitize data)  
3. Input required data (text, topic, outline, dataset)  
4. View generated output and validation results  

## 🔒 Citation  
No citation information or academic attribution details provided.  

---  
*Note: This summary was created based on the provided README content and repository metadata.*