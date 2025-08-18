<!-- Original Repository Metadata
Repository: FinAgent
URL: https://github.com/StamKavid/FinAgent
Stars: 41
Language: Jupyter Notebook
Description: AI multi-agent system for comprehensive Bitcoin (BTC) analysis, combining financial news, market performance, and AI-driven price predictions for investment recommendations.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-01 08:23:31
-->

# 📘 FinAgent: A Multi-Agent System for Bitcoin Analysis and Forecasting (0⭐)

## 🌐 Repository Link  
https:// github.com/StамKavid /FinAgent  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-agents with specialized roles working collaboratively  
- ** Evidence:** Found keywords such as "multi-agent" and "agents working in consort"  
- Additional relevant categories: **Reflection & Adaptability**  
  - The system integrates adaptive components through agent collaboration and dynamic decision-making  

## ✍️ Description  
FinAgent is a multi-agent AI system focused on analyzing and forecasting Bitcoin (and other cryptocurrencies) using a combination of data acquisition, exploratory data analysis (EDA), feature selection, time-series modeling, and multi-agent reasoning. It includes:  
- A **Financial Analyzer Agent** for summarizing news and market reports  
- An **Investigation Analyst Agent** conducting financial and market analysis  
- an **Investor Advisor Agent** synthesizing insights into investment recommendations  
- Machine learning models for price forecasting and pattern recognition  
- Visualizations including candlestick graphs, correlation matrices, and adjusted close price plots  
- Integration of external data sources like Yahoo Finance, Fear and GreED Index, and FRED  

## 🔍 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.  

## 💼 Method/ Approach  
Finagent employs a **multi-agent system** where specialized agents collaborate to perform tasks such as:  
1. **Data Acquisition**: Using `yfinance` to retrieve historical price and trading volume data for BTC, ETH, and other cryptocurrencies.  
2. **Preprocessing**: Cleaning and preparing data for analysis.  
3. **Explorative Data Analysis**: Generating visualizations such as candlestick plots, correlation heatmaps, and trading-volume graphs.  
4. **Feature Selection**: Building tree-based models for identifying significant features.  
5. **Time-Series Modeling**: Training predictive models for BTC price forecasting.  
6. **Multi-Agent Reasoning**: Leveraging the `crewai` framework to combine insights from multiple agents into a final investment recommendation.  

Key technologies include Python, Pandas, NumPy, Matplotlib, Seaborn, mplfinance, Quantstats, and crewai.  

### 📌 Core Architecture Highlights  
- Modular design with distinct agent responsibilities  
- Integrated data pipelines for automated processing  
- Visualization tools for interpreting results  
- Predictive modeling for price forecasts  

## ⚙️ How to use  
To run FinAgent, follow these steps:  

### 1️⃣ Install Dependencies  
Ensure you have Python installed (`>=3.9`). Then install required packages via pip:  
```bash
pip install yfinance==0.4.0 mplfinance==1.0 pandas==2.0 numpy==1.* matplotlib==3.7 seaborn==0.* quantstats==0.*
pip install crewai==0.
```

### 2️⃝ Fetch Historical Data  
Use the `yFinance` library to download historical price datasets:  
Example:  
```
import yFinance as yF
btc = yF.download('BTC- USD', start='2008-1-1', end='2-1')
```

> Note: Ensure the correct ticker symbol and date range are used for desired assets.

### 3️₣ Run the Multi-Agent Framework  
Initialize and execute the multi-agent workflow using the `CrewAI` framework:  
Sample code snippet:  
> ```python
from crewai import Crew, Agent, Task
# Define agents and their tasks
financial_analyst = Agent(...)
research_analysist = Agent(...) 
investment_advisor = Agent(...)

# Assign tasks
task1 = Task(...)
task2 = Task(...) 
task3 = Task(...)

crew = Crew(agents=[financial_analist, research_analysts, investment_advisor], tasks=[task1, task2, task3])
result = crew.kickoff()
print(result)
```

Replace placeholders with actual agent definitions and task logic.  

> ⚠️ For full functionality, refer to the complete implementation within the repository.  

---

## 📘 Citation  
No citation information was provided in the repository documentation.