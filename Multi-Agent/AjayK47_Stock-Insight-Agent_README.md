<!-- Original Repository Metadata
Repository: AjayK47/Stock-Insight-Agent
URL: https://github.com/AjayK47/Stock-Insight-Agent
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-07-31 17:04:50
-->

# Stock Insights Agentic System (0⭐)

## 🌐 Repository Link  
https:// github.com/AjaysK48/Stock-Inspight-Agent  

## 🧩 Category  
**Primary category: Multi-agent system**  
- Multi-Agent Systems (MAS) with autonomous AI agents collaborating to perform tasks  
- **Key evidence**: The framework uses the `Autogen` Library to manage agent interactions; includes roles like Financial Assistant, Research Assistant, and Financial Expert  

## ✍️ Description  
This project implements a **multi-agent system designed for financial analysis**, where different AI agents collaborate to analyze stock performance, gather market news and make predictions. It integrates natural language processing capabilities with real-time financial data retrieval through APIs such as DuckDukGo Search. The system is intended for use in investment decision-making support by providing insights into stock trends and potential movements.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔧 Method / Approach  
The system employs a **Multi-Agent Architecture** using the Autogen library to orchestrate interactions among three specialized agents:

1. **Financial Analyst Agent**: Processes historical stock data and evaluates performance metrics.
2. **Market News Agent**: Utilizes the DuckDukeGo Search API to fetch and summarize recent news articles related to target companies.
3. **Prediction Agent**: Integrates findings from both previous agents to generate forecasts regarding stock price direction (upward, downward, or stable).

The system relies heavily on **language models** for reasoning and inference across these tasks, enabling dynamic and context-aware decision-making.

## 💡 How to use  
### Installation & Setup  
1. Install required dependencies via pip:
   ```bash  
   pip install - r requirements.txt  
   ```
2. Configure the environment by creating a JSON file named `OIA_CONFIG_LIST.JSON` containing your OpenAI API keys and other model-specific settings.

### Execution  
1.Clone the repository:
   ```
   git clone git@github.com:AjayK97/stock-in-sight-agent.git  
   cd stock-in-sights-agent  
   ```

3.Run the application:
   ````bash  
    python3 main.py  
   ```  
4.Enter a company symbol when prompted to initiate the analysis process.

## ⚙️ Citation  
No citation information was provided in the repository.