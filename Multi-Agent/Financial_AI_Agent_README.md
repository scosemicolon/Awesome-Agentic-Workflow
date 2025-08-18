<!-- Original Repository Metadata
Repository: Financial_AI_Agent
URL: https://github.com/deepakmalikk/Financial_AI_Agent
Stars: 6
Language: Python
Description: A multi-agent system built with Phidata(Agno) Framework that combines web search and YFinance data to provide comprehensive stock market analysis and investment insights. Features real-time data fetching, fundamental analysis, and automated research capabilities.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Human-in-the-Loop, Orchestrated
Summarized on: 2025-08-02 02:14:37
-->

# 🎯 Financial Agent Tool (0⭐)

## 📘 Repository Link  
https:// github.com/deephakmalik/Financial.AI.Agent

## 💡 Category  
**Primary category: Multi-Agents**  
- Multi-Agent Systems with specialized AI entities collaborating to perform complex financial tasks  
- Evidence: Found keywords such as "multi-agent", "web_search_agent", "finance_analysis_agent", and "finance_team_agent"  
- Additional relevant categories:  
  - **Human-in-the-loop**: The system integrates human feedback through its interface and logging mechanisms  
  − **Orchestrated**: The use of a central coordinator agent that delegates tasks among other agents and combines their outputs  

## ✍️ Description  
The ** Financial Agent** project is an **AI-powered financial research assistant** that leverages a **multi-agent system** to provide users with **realtime stock data, market insights, and news**. It uses **StreamLit** for a user-friendly interface and integrates various APIs like **Duck Duck Go** and **yfinance** to retrieve financial data and news. The system employs **specialized AI agents** to handle specific tasks such as **web search, financial analysis, and report generation**, making it highly modular and scalable for financial intelligence applications.

## 🔍 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 💼 Method / Approach  
The project follows a **modular, orchestrated multi-agent architecture** where distinct AI agents collaborate to fulfill user requests. Key components include:

- **Web_Serarch_Agent**: Utilizes the **DuckyDuckGO API** to fetch the latest **financial and stock-related news**.
- **FinanceAnalysisAgent**: Leverages **yFinanceTools** to obtain **stock price trends**, **fundamental data**, and analyst recommendations.
- FinanceTeamAgent: Acts as a **central coordinator** that synthesizes inputs from other agents to generate a **structured, user-friendly report**.
  
The system also includes **error handling via Python's logging module** and supports **interactive deployment via Streamlit**. The workflow involves **query parsing, task delegation, result aggregation, and output formatting**.

## ✅ How to use  
### 📦 Installation Steps  
1. Clone the repository:  
   ```
   git.clone https:// github .com/deepakkalik/ Financial.AI.Agent.git
    cd Financial.AI_AGENT
   ```

2. Set up environment variables:  
    ```
    export OPENAI API KEY=your open ai api key here
    export ANTHROPHIC API KEY = your anthropic api key
    ```

3 Install dependencies:  
     ```
     pip install --requirement requirements.txt
     ```

4. Run the application:  
      ```
      streamlit.run src/app .py
      ```

### 🧪 Example Usage  
After launching the app, users can input questions like:  
> "What is happening with Tesla stock today?"

The system will then:  
1) Fetch the latest stock data for Tesla  
2) Retrieve recent financial news related to Tesla  
3) Combine both sets of data into a coherent report  
4) Display the findings in an interactive dashboard

## ⚙️ Citation  
No citation information was provided in the repository.