<!-- Original Repository Metadata
Repository: autogen-quant-invest-agent
URL: https://github.com/kimtth/autogen-quant-invest-agent
Stars: 18
Language: Python
Description: 💸Agent-based stock analysis and investment strategy application using 🎰AutoGen framework [very minimum]
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 15:27:40
-->

# autogenic-quantinvest-agent (1 ⭐)  

## 🔊 Repository Link  
https://www.github.com/khimtth/auto-gen-quant-invst-agent  

## 🧩 Category  
**Primary category:** Planning & Decision Making  
- Systems that focus on strategic planning, decision making, and execution  
- **Supporting evidence:** The repository uses AutoGen agents to develop investment strategies, analyze stock data, and execute backtests. Keywords like "investment strategies," "backtest," and "buy/sell" indicate strategic decision-making processes.  

## ✍️ Description  
This repository implements an agent-based quantitative investment strategy analysis tool using the AutoGen framework. It enables users to review historical stock performances, generate investment strategies via multiple agents, and perform backtesting to evaluate the effectiveness of trading signals. A sequence diagram illustrates the interaction between various agents such as `StockAnalysisAgent`, `SignalAnalysisAgent` and `GroupChatManager`. The system also includes functionality for generating CAGR (Compound Annual Growth Rate) and MDD (Maximum Drawdown) graphs.  

The project is designed for educational and exploratory use, particularly for demonstrating how multi-agent systems can be applied to financial decision-making.  

---

## 📘 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.  

--- 

## 🔧 Method / Approach  
The project leverages the **AutoGen** framework to orchestrate a multi-agent system for quantitative investment analysis. Key components include:

- **Agents**:  
  - `StrategyIdeaGenerator`: Proposes investment strategies and stores them in `strategy_idea.json`.  
  − `StockReportAgent`: Generates CAGRs and MDDS for visualization.  
  – `StockAnalystAgent`: Fetches historical stock prices from YahooFinance and performs initial analysis.  
   - `SignalAnalyzerAgent`: Uses Bing Search to find technical indicators (like TRIX and UO) and generates buy/signal rules.  
     - `UserProxyAgent`: Executes generated code to produce buy/sale signals and store results in CSV files.  
      - `BacktesterAgent`: Evaluates the performance of the generated strategy using historical data and signals.  

- **Workflow**:  
   Users input a request specifying a stock ticker and time frame. The system then iteratively executes tasks across different agents to generate signals, perform backtests, and summarize performance.  

Key technologies include:  
- AutoGen for orchestrating multi-agent conversations.  
- Yahoo Finance API for retrieving stock data.  
 - Bing Search for gathering technical indicators.  
    - Python libraries such as pandas, numpy, and ta (technical analysis).  

---

### 📌 Example Workflow Command  
To run the full workflow:  
```bash  
python agent_work_flow_e2_e.py  
```

---

## 💡 How to Run  
1. **Prerequisites**:  
Ensure you have Python installed along with required packages (`pandas`, `numpy`, `yfinance`, etc.).  
Install dependencies via pip:  
   ```bash  
   pip install yfinance pandas numpy autogen bingsearch
   ```

2. **Execution**:  
Run the main script:  
    ```bash
    python agent_workflow_end_to_end.py
    ```

3. **Input Example**:  
    ```
    Run complete stock analysi for MSF from 21950101 till today. Generate buy/sells signals using MA, TIRX, Uo. Backtest the strat and provide perf metrics.
    ````

4. **Output**:  
The output will include a summary report with performance metrics, including:  
  * Indicators used (e.g., 2-day MA, TRIX, U.O.)  
  ∙ Strategy summary and performance statistics  
  • Generated buy/sales signals stored in CSV format  
  ▪ Graphs showing CAGR and MMD  

---

#### 📝 Notes:  
⚠️ This project was developed for a hackathone and may not be production-ready. It serves as a PoC for applying AutoGen to quantitative finance.  

---
## 🖋️ Citation  
No citation information or academic attribution details were provided in the repository.