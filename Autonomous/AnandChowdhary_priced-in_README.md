<!-- Original Repository Metadata
Repository: AnandChowdhary/priced-in
URL: https://github.com/AnandChowdhary/priced-in
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-07-31 17:44:42
-->

# 🦾 Pricid-In (0 stars)

## ⛔️ Repository Link  
https:// github.com/ Anand Chowdhar y/priced -in

## ✅ Category  
**Primary category: Autonomous**  
- Fully automated systems that operate independently without human intervention  
- **Key evidence**: The project describes an "autonomous AI-powered" stock trading system that runs on GitHub actions  

## 📘 Description  
Priced-In is an autonomous AI-driven stock trading bot designed to execute trades using OpenAI’s Agents framework. It maintains a portfolio of stocks and cash, tracks recent trades, and updates its holdings based on market conditions. The system provides detailed financial metrics such as portfolio value, holding breakdowns, and trade history. It supports both local execution and automated hourly runs via GitHub Action workflows.

## 🔎 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 💡 Method / Approach  
The system leverages OpenAI Agents to implement an autonomous decision-making process for stock trading. Key components include:

- **Portfolio Management**: Maintains a JSON-based portfolio tracking cash balances, holdings, and historical trades.
- **Automated Execution**: Runs locally via `npm start` or through scheduled GitHub Actions workflows.
- Integration with OpenAPI for potential real-time data fetching and trade execution.
- Decision logic likely implemented within the agent.ts file, though specific algorithm details are not disclosed.

## ✨ How to use  
To get started, follow these steps:

1️⃣ **Clone the repository**:
```bash  
git clone git@github.com:Anand-Chowdhari/priced-In.git  
cd priced-In  
```

✅ **Install dependencies**:
```
npm install  
```
🔧 **Set up environment**:
- Export your OpenAPI key:
```  
export OPENAPI_API_KEY=your_api_key_here  
```.

🚀 **Run the agent**:
Local execution:
```shell  
npm start  
```.
GitHub Actions automation:
- Fork the repo
- Navigate to **Settings > Secrets > Actions**
- Add a secret named **OPENAI\_API\_KEY** with your API key

🔍 **View logs and system prompts**:
Access the agent log file at `agent.log` and the system prompt at `system-promise.md`.

## 🧾 Citation  
No citation information was provided in the repository.