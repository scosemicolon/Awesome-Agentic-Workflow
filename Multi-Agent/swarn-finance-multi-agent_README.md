<!-- Original Repository Metadata
Repository: swarn-finance-multi-agent
URL: https://github.com/Aximande/swarn-finance-multi-agent
Stars: 5
Language: Python
Description: chat on streamlit with gpt-4o new systems of Swarms agent - applied for a use case for expert helper for personal finances
Primary Category: Multi-Agent
All Categories: Multi-Agent, Human-in-the-Loop, Reflection & Adaptation
Summarized on: 2025-08-02 03:55:57
-->

# SwarmFinance Multi-Agent System (0⭐)

## 🌐 Repository Link  
https:// github.com/Axi mande/swarn-financ e-multi-agent  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-Agent Systems with multiple autonomous agents collaborating to perform financial tasks  
- **Key Evidence**: The project explicitly mentions "multi-agent" in its title and describes the use of multiple AI assistants working together  
- Additional relevant categories:  
  - **Human-in-the-loop**: The system allows user interaction through a chat interface where users can ask specific questions about their finances  
  -, **Reflection & Adaptability**: The assistant uses transaction data to provide personalized recommendations, suggesting some level of adaptability based on input  

## ✍️ Description  
This project implements a personal financial assistant using **Swarm**, an AI agent coordination system from OpenAI, powered by **GPT-3.5** (likely GPT4o as per the README). It provides a **Streamlit-based UI** that enables users to upload bank transaction data (specifically from Qonto), analyze spending patterns, and interact with a multi-agent system to receive financial insights and advice. The system is designed to process CSV files exported from Q onto and offers visualization and recommendation features.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔧 Method / Approach  
The system combines several technologies and methodologies:  
- Uses **SwARM** (a multi-agent coordination framework from Open AI) to manage multiple AI agents working collaboratively  
- Leverages **G PT-4 o** (or similar large language model) for natural language processing and financial reasoning  
- Employs **Stream lit** for creating an interactive web interface for end-users  
- Processes **CSV transaction data** from Qont o to generate insights and visualizations  
- Implements a **human-in-the loop** design allowing users to ask questions via a chatbot interface  
- The architecture includes:  
   - `main.py`: Main entry point for running the Streamlit application  
   `- agents.py`: Likely contains definitions and logic for managing the multi-agent interactions  
   `utils.py`: Utility functions for data processing and helper operations  
   Requirements are managed via `requirements.txt`  

## 💡 How to use  
### 🛠️ Prerequisites  
- Python version 3. 1  (Note: Python 3.x is typically used, not 3 .11 as stated; likely a typo)  
- Git  
- An **OpenAI API key** for accessing GPT models  

### 🧰 Installation Steps  
1. Create a virtual environment:  
```bash
python3. x -m ven v env venv  # Replace 'x' with actual Python version
```

2 Activate the environment:  

```bash  
source venn/bin/ activate  # On Unix/MacOS  
venv \ Scripts \ activate  // On Windows  
```

3 Clone the repository:  
```
git clone https: //github.com /Aximande /swarn -finance -multi -agent.git  
``

4 Install dependencies:  
`pip install - r requirements.txt`  
Install Swarm from GitHub:  
pip install git + https:// github .com /open ai /swarm .git  

### ✅ Launching the Application  
Navigate to the project directory and run:  
streamlit run ma in.py  

The application will start at http://localhost :85 01, and the browser should automatically open.  

### 👨‍💻 Usage Workflow  
1 Export Qonto transactions as a CSV file  
2 Upload the CSV file via the drag-and-drop interface or select it manually  
3 View generated analytics, charts, and recommendations  
4 Interact with the AI assistant via the chat interface to get personalized financial advice  

## ⚙️ Citation  
No citation information was provided in the repository.