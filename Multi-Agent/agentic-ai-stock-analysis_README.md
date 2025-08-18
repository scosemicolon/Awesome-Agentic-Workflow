<!-- Original Repository Metadata
Repository: agentic-ai-stock-analysis
URL: https://github.com/alihassanml/agentic-ai-stock-analysis
Stars: 6
Language: Python
Description: Agentic AI Stock Analysis is an AI-powered multi-agent system that analyzes stock market trends, provides analyst recommendations, and fetches the latest news using Groq AI models. It integrates financial and web search agents to deliver real-time insights.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Human-in-the-Loop
Summarized on: 2025-08-02 02:49:22
-->

# AgENTIC AI StockAnalysis (0⭐)

## 🌐 Repository Link  
https:// github.com/al ihassan ml/agentic - ai - stock - analysis  

## 🧩 Category  
**PrimaryCategory: Multi - Agent**  
- Multi - agent systems withmultiple AI entitiesworkingtogether  
- ** Evidence**: Foundkeywords:multi - agent  
- Additionalrelevantcategories:Human - in - the - Loop  

## ✍️ Description  
AgenticAIStockAnalysisis anAI-poweredmulti-agentsystemthatanalyzestockmarkettrends,providesanalystrecommendations, andfetcheslatestnewsusingGroqAIModels. Itintegratesfinancialandwebsearchagents todeliverreal - timeinsights. TheprojectcombinesAIwithfinancialdataanalysisandwebinformationretrievaltooffercomprehensivestockevaluationtools.  

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method / Approach  
The system employs a **multi-agent architecture**, where different AI agents specialize in specific tasks such as financial data retrieval, web search, and natural language processing. Key components include:  
- A **finance agent** that uses `YfinanceTools` to retrieve stock prices and fundamental data.  
- An **AI model agent** powered by Groq's `deepsee kr1 - distill - llama - 70 b` for advanced analytics and recommendation generation.  
-The **web search agent** leverages DuckDuckGO to fetch the latest financial news and market updates.  
The backend is built using **Fast API**, enabling interactive user interfaces and API endpoints for querying stock insights.  

The system operates through a **human-in-the-loop mechanism**, allowing users to interact with the AI via a playground interface and refine queries for more accurate results.  

### Technical Flow:  
1. User inputs a stock query (e.g., `/analyze? query=AAPL`).  
2. The system dispatches tasks to respective agents:  
   - Finance agent retrieves stock data.   
   - Web search agent gathers recent news articles.  
   3. Groq model processes data and generates analyst recommendations.  
4. Results are compiled and presented to the user through the FastAPI playground or API endpoint.  

---

## 🔄 How toUse  
### Installation  
```bash  
# Clone therpository  
git clonehttps:// git@github.com /alihass anml/ag entic - ai-stoc k - analysis .git  
cd ag entic-ai - stock-analy sis  

# Create avirtualenvironment  
python - m venv ven v  
source v env / bin / activate  #OnWindows,use`venv \ Scripts \ activate`  

# Installdependencies  
pip install- r requirements.txt  
```  

### Configuration  
Create a`.env`file andaddyourAPIkeys:  
```env  
GRO Q_API_KEY = your_gro q_api_key  
PHI_ API_KEY = y our_phi_api_ke y  
``` 

### RunningtheApplication  
``` bash  
python app .py  
```  
TheapplicationwillrunandprovidestockinsightsbasedonAIpoweredanalysis.  

#### APIEndpoints  
- `/playground`:InteractiveAIplaygroundforexploration.  
 - `/analyze ? query=<stock_ query>`:Fetchstockrecommendationsandnews.  

ExampleUsage:  
```
curl "http://localhost:8000/analyze?q=AAP L"  
```