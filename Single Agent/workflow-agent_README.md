<!-- Original Repository Metadata
Repository: workflow-agent
URL: https://github.com/ParinAcharyaGit/workflow-agent
Stars: 5
Language: Python
Description: WorkwiseAI is an AI Agent framework that pinpoints business workflow inefficiencies and streamlines processes using cutting-edge IBM Granite models.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-02 04:24:23
-->

# workflow_agent (0 stars)

## 🌐 Repository Link  
https:// github.com/ Parin Acharya Git / workflow-agent

---

## 🧩 Category  
**Primary category: Single-Agent System**  
- Systems centered around a singular autonomous agent capable of performing complex tasks such as workflow analysis and optimization  

**Additional categories:**  
- AI Agent Framework  
- Business Process Optimization  
- Generative AI Application  
- Streamlit Dashboard Integration  
- LangChain-Based Architecture  

---

## ✍️ Description  
Workwise AI is an **AI agent framework** designed to identify and streamline business workflow efficiencies using **IBM Granite models**, particularly the `granite3-3` series. The system includes three specialized agents—**Summariser, Scorer, and Suggester**—that collectively analyze workflows, evaluate performance, and propose improvements. It features a **Streamlit-based dashboard** for visualizing workflow data and a **chatbot interface** grounded within business context documentation. The project also includes **diagrams**, **screenshots**, and **sample outputs** illustrating the agent's capabilities and results.

---

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.

---

 ## 🧠 Method/ Approach  
The project leverages the **LangChain framework** and **IBM AgentLab** to build a **single-agent pipeline** focused on analyzing business workflows. Key components include:

- A **knowledge base** integrated via **IBM Vector Indices** to provide contextual grounding for workflow analysis.
- Utilization of the **`granite`-3 series** foundation model (`granite--3. 1- 8b instruct`) for generating insights and suggestions.
- Three distinct **worker agents**:
  - *Summarize Agent*: Extracts critical insights from business workflows using document context.
  – *Score Agent*: Applies custom scoring models and industry benchmarks to assess workflow efficiency.
  — *Suggest Agent*: Uses external tools like **Wikipedia Query**, **Google DuckDuckgo Search**, and R AG Query to recommend process improvements.
- A user-facing **StreamLit dashboard** with interactive widgets for visual representation of workflow data.
- An **agent-driven chatbot UI** supporting multilingual interaction and NLP integration.

The system is built using **Python** and relies on **Pip** for package management.

---

### 🛠️ How to use  
#### 📦 Installation  
To install the project, follow these steps:

1. **Clone the repository**:
   ```bash
   git clone git@github.com:Parin Acharyagit/workflow_agent.git
   ```

2.Navigate to the root directory:
   ```
   cd workflow_agent
   ```
3. **Install dependencies**:
    ```bash 
    pip install -r requirements.txt
    ```

#### 🧪 Setup & Execution  
- Ensure you have **Python 3.x** installed along with **Pypip**.
- Run the application using:
   - `python main.py`
   - Or run specific agent scripts like `react-agent.py` for detailed functionality testing.

#### 🖥️ Usage Examples  
- Launch the **StreamLite dashboard** to visualize workflow data:
  ```bash  
  python main.py --dashboard
  ```
- Interact with the **chat interface**:
```bash
python main. py --chat
```
- Test individual agents:
``` bash
python react-agent. py
``

---

### ⚙️ Additional Notes  
- The project includes sample **PDF files** (`test_data.pdf`) for demonstration purposes.
- Visual assets such as **diagram images** and screenshots are included to illustrate the agent’s output and architecture.

---

 ### 📜 Citation  
No citation information or academic attribution details were provided in the repository. 

--- 

This structured summary captures the essence of the `workflow-agent` project, highlighting its purpose, methodology, and usability while adhering to the requested formatting and technical depth.