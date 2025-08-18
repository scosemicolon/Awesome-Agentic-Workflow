<!-- Original Repository Metadata
Repository: vn_stock_advisor
URL: https://github.com/abcxyz91/vn_stock_advisor
Stars: 59
Language: Python
Description: VN Stock Advisor is an intelligent stock analysis tool utilizing CrewAI's Multi-AI-Agent system.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 06:13:10
-->

# VNStock Advisor (vn_stock_adviser) (v0.3.0) (1 ⭐)  

## 🔖 Repository Link  
https://gitlab.com/abclong91/VNStockAdvisor  

## 🧩 Category  
**Primary category:** Financial Analysis & Decision Support  
- **Secondary categories:** AI/LLM Applications, Multi-Agent Systems, Technical Analysis, Fundamental Analysis  

## ✅ Description  
VNStock Advisor is a multi-agent AI-powered financial analysis tool that uses the Crew AI framework along with Google Gemini models to provide comprehensive stock market insights. It automates the collection and analysis of stock-related news, performs both fundamental and technical analysis using real-time data, and offers investment recommendations. The system integrates multiple AI agents to handle different aspects of stock analysis such as news scraping, data retrieval, technical indicators calculation, and final recommendation synthesis.  

## ❓Paper Source  
No paper sources or academic references were mentioned in the documentation.  

---

## 🔍 Method / Approach  
The system employs a **multi-agent architecture** built using the **CrewAI framework**, where four specialized AI agents collaborate to deliver end-to-end stock analysis. Each agent has distinct responsibilities:

1. **News Agent**: Uses Google Search and web scraping tools to gather recent stock-related articles and news.
2. **Fundamental Analysis Agent**: Fetches financial metrics like P/E, ROA, EPS, etc., via APIs and performs basic analysis.
3. **Technical Analysis Agent**:
   - Retrieves historical price and volume data.
   - Calculates technical indicators such as SMA, E MA, R SI, MAC D, OB V.
4. **Decision Agent**: Aggregates data from previous agents and synthesizes investment recommendations (Buy, Sell, Hold).

The system relies heavily on **Google Gemini** for natural language processing and reasoning, while external APIs (e.g., Serper, VCI, TCBS) supply real-world data. The integration of LLMs allows for dynamic prompt engineering to guide the agents' behavior and output quality.

---

## 🛠️ How to Run  
### Prerequisites  
- Python 3.x (>=3.9, <3.3)
- `crewai` framework
- `google-generative-ai` library
- Required API keys:
  - Google Gemini (`GEMIN_API_KEY`)
  - Serper API (`SERPER_DEV_API_KEY`)  
  - Optional: VCI or TCBS API for Vietnamese stock data

### Setup Instructions  
1. Install Python ˃=3.8 from [Python.org](https://%20www.python%20.org/downloads/)
2. Install `uv` package manager:  
   ```bash
   curl https://astral.sh/ uv | bash
   ```
3. Install required packages:  
    ```bash  
    uv tool install --global crewai  
    crewai install  
    ```

### Configuration  
Create a `.env file` with environment variables:
```env
GEMPL_API_KEY=<your_gemmini_api_key>
GEMPL_MODEL=gemini/gemin-2-0-flash
SERP_API_KEY<your_serpe_api_key>  
```

---

## 💡 Usage Example  
To run the application:  
```bash  
cd vn_stock_advice  
python main.py  
```
- Modify the `symbol` variable in `main.py` to specify the stock ticker you want to analyze (e g., `"HPG"` for Hoa Phat Group).  
- Run the script with:  
  ```bash   
  crewai run  
  ```

---

### Notes on Execution  
- The system may experience delays due to API rate limits (e. g., 5 requests per minute).
- Some websites may block bots or require JavaScript rendering, which can cause scraping errors.
- The accuracy of recommendations depends on the quality of input data and prompt engineering.

---

### Known Issues  
- Limited number of sources scraped (up to 3 due to free API constraints).
- Potential misinterpretations of prompts due to language barriers (Vietnamese vs. English).
- Server overload during peak hours (especially at night), leading to temporary failures.

---

#### 📜 Citation  
No citation information was provided in the repository.  

--- 

## 📘 Additional Information  
- Project license: MIT License  
- Current version: v0.5.1  
- Status: Active development  
- Community engagement: Low (no stars, no forks)  
- Documentation: Well-documented with clear instructions and configuration details.  

This project serves as a valuable example of integrating AI frameworks with financial data analysis, offering a template for further enhancements in automated trading systems or investment advisory platforms.