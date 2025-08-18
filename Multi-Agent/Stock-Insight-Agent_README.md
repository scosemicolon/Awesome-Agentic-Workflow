<!-- Original Repository Metadata
Repository: Stock-Insight-Agent
URL: https://github.com/AjayK47/Stock-Insight-Agent
Stars: 10
Language: Python
Description: Multi-Agent Framework to Analyse investments into Stocks
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 20:58:01
-->

# Stock Insights Agentic System (0⭐)

## 🌐 Repository Link  
https:// github.com/AjaysK48/Stock-Inspight-Agent  

## 🧩 Category  
**PrimaryCategory: Multi-Agents**  
- Multi-Agent Systems with multiple specialized AI entities collaborating to process financial data and generate insights  
- ** Evidence**: Found keyword: "multi-agent system", "multiple agents"  

## ✍️ Description  
This project implements a multi-agents framework designed to analyze stock market data and predict company stock performances. It uses advanced language modeling techniques to process both quantitative financial data (e.g., stock prices) and qualitative information from market news. The system comprises three distinct agent roles: Financial Assistant, Research Assistant, and Financial Expert, all interacting through the Autogen library to deliver comprehensive stock insights.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔧 Method / Approach  
The system employs a **multi-agent architecture**, where different agents specialize in specific tasks such as data retrieval, analysis, and prediction. Key components include:

- Utilization of the **Autogen library** for managing agent communication and collaboration.
- Integration with **DuckDuckGO Search API** to fetch recent market-related news articles.
- Data processing pipelines for retrieving and analyzing historical stock price data.
- Predictive capabilities based on combined analysis of financial metrics and news sentiment.

The system is designed to support real-time financial data integration via external APIs, enabling dynamic updates and more accurate predictions.

---

## 🛠️ How to use  
### Installation & Setup  
1. **Clone the repository:**  
   ```bash  
   git clone git@github.com:AjayK97/stock-inights-agent.git  
   cd stock-inights-agents  
   ```

   > Note: The original URL appears to be incorrect (`your- username`), so ensure you're cloning from the correct repository.

2. **Install Dependencies:**  
    Ensure you have **Python 3x** installed. Then run:  
    ``` bash  
    pip install - r requirements.txt  
    ```:  
    This installs required packages like `autogon` and `duckdukgoogle_search`.

3. **Configuration:**  
     Create a JSON file named `OIA_CONFIG_LIST,json` with the necessary model configurations (e. g., OpenAI API keys).

4. **Run the Application:**  
      Execute the main script:  
      ```bash   
      python main. py  
      ```

      Follow prompts to input a company’s name, then observe the system’s output including stock price analysis, news summary, and predictive insight.

---

### Example Workflow  
After entering a company like `"Apple Inc."`, the system performs the following actions:  
- Retrieves the latest stock price.  
- Analyze its performance over last 30 days.  
Gather recent news articles related to Apple.  
Generate a prediction on whether the stock will grow, decline or remain stable.

---

#### Key Commands  
- `python main.py`: Launch the application.  
  - Prompts user for company name.  
   - Outputs results in terminal.

---

# 📜 Citation  
No citation information was provided in the repository.