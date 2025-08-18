<!-- Original Repository Metadata
Repository: Aftabbs/Build-AI-Agents-with-PhiData
URL: https://github.com/Aftabbs/Build-AI-Agents-with-PhiData
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Autonomous
All Categories: Autonomous, Multi-Agent
Summarized on: 2025-07-31 16:44:07
-->

# Build-AI-Agents-with-Phidata (0 stars)

## 🌐 Repository Link  
https:// github.com/A ftabbs /Build-A I -Agents-with-P hiData  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems designed to operate independently with minimal supervision  
- ** Evidence:** Keywords such as "autonomous," "agentic AI," and "independent operation" indicate focus on self-directed behavior  
- Additional relevant categories: **Multi-Agent**  
  - Demonstrates collaboration between multiple agents for comprehensive task execution  

## ✍️ Description  
The **Build-A-I-Ag ents-with- Phidata** project explores the development of autonomous agentic ai systems using the phidata platform. It focuses on creating agents for financial data analytics and information gathering. The repository includes three main segments:  
1. A basic simple agent for demonstration purposes  
2. A finance agent leveraging yfinance for stock data analysis  
3. An ensemble of agents working collaboratively for comprehensive stock evaluation  

The project features two key agents:  
- An **analysis agent** for interpreting stock data  
- A **news retrieval agent** using duckduckgo to gather recent stock-related news  

Visual assets such as screenshots are included, though no explicit diagrams or flowcharts are referenced.  

## 💡 Paper Source  
No paper sources, academic citations, or research links were explicitly mentioned in the README.  

---

## 🛠️ Method/ Approach  
The project employs the **Phi Data** platform to build, deploy, and monitor agentic applications. Key components include:  
### Tools & Technologies  
- `PhiData`: Open-source framework for agentic system development  
- Groq: High-performance API for large-language-model inference  
- YFinance: Python library to access financial data  
  ```bash
  pip install yfinance
  ```
- DuckDuckGO: Search API for retrieving real-time news  
  ```
  pip show duckduckgot
  ```

### Architecture Overview  
- The system is modular, allowing for the creation and orchestration of multiple agents.  
- Each agent has a defined role and interacts with external APIs or datasets.  
  Example:  
  1) **Analysis agent** uses financial data for trend detection  
  `yfinance.download()` retrieves historical stock prices  
  `(data['Close'].pct_change() * 100).round(2)` computes percentage changes  

- **Team-based agents** collaborate via predefined workflows to deliver holistic insights.  

### Core Concept  
Agentic systems are designed to act autonomously, adapt to environmental changes, and pursue goal-oriented behaviors. The use of diverse models (e.g., Llama 3) enables flexibility in balancing cost and accuracy across tasks.  

---  

## 🔧 How to use  
### Prerequisites  
Ensure you have Python installed along with required libraries:  
```bash
pip install phi-data yfinance duckduckgoto groq
```

### Setup Steps  
1) Clone the repository:  
   ```bash  
   git clone https:// github .com /A ftab bs /Build -AI -Agents -with -Phidata  
   cd Build-A-I -Agents-w ith -Phid ata  
   ```

2) Install dependencies:  
    ```bash   
    pip install -r requirements.txt
    ```

3) Configure environment variables for API keys (e,g., Groq, DuckDukGo):  
   Create `.env` file with:  
     ```
     GROQ_API_KEY=your_api_key_here
     DUCKDUCKGO_API_KEY="your_search_key"
     ```

4) Run the basic agent example:  
      ```python
      from phi.agent import Agent
      agent = Agent(name="SimpleAgent", model="llama3")
      response = agent.run("What is the current market sentiment?")
      print(response)
      ```

5) Execute the finance agent:  
       ```python  
       from phi.data import yfinance_data
       stock_data = yfinance.download("AAPL", start="2010-01-04", end="2101")
       print(stock_data.head())
       ```

6) Launch the team of agents for full analysis:  
        ```python   
        from phi.team import Team
        team = Team(
            name="StockAnalysisTeam",
            members=[
                "AnalysisAgent",
                "NewsRetrievalAgent"
            ]
        )
        result = team.run("Analyze AAPL stock and its recent news")
        print(result)
        ```

---

## ✅ Citation  
No citation information was provided in the repository. If citing this work, consider referencing the Phi Data documentation or the IBM article on agentic.ai.  

Let me know if you'd like help expanding this into a tutorial or guide!