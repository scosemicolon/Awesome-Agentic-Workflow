<!-- Original Repository Metadata
Repository: priced-in
URL: https://github.com/AnandChowdhary/priced-in
Stars: 31
Language: TypeScript
Description: 💰 Autonomous AI stock trading agent running on GitHub Actions
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 10:39:22
-->

# 🐍 Pricid-In (0⭐)

## ⛔ Repository Link  
https:// github.com/ Anand Chowdhar y/priced -in  

## 🧩 Category  
**Primary category: Autonomous**  
- Fully automated systems capable o f self-directed operation  
- **Evidenc e**: Found keyword s: autonomous, AI-powered, GitHub Actions  

## ✅ Description  
Priced-In is an autonomous AI-driven stock trading bot that executes buy/sell operations using OpenAI’s Agents framework. It maintains a dynamic portfolio of stocks and cash, with real-time tracking of holdings and trade history. The system runs locally or through scheduled GitHub Actions workflows, leveraging OpenAI APIs for decision-making.  

## 🔎 Paper Source  
No paper sourc e mentioned  

## 💡 Method / Approach  
The system uses OpenAI Agents to make trading decisions autonomously. Key components include:  
- A portfolio management module that tracks cash balances and stock holdings  
- Trade execution logic that interacts with financial markets  
- GitHub Actions integration for automated hourly trading sessions  
- Logging and monitoring capabilities to track performance and decisions  

The agent analyzes market data and makes trading decisions based on predefined rules or learned patterns. The implementation includes TypeScript code for the agent logic, along with configuration files for system prompts and secrets.  

The portfolio state is maintained in a JSON file (`portfolio.json`) which stores:  
1. Available cash  
2. Current stock holdings (tickers and quantities)  
3. Historical trade records  

## ⏱️ How to use  
### Installation  
1.Clone the repository:  
```bash  
git clone git@github.com:Anand-Chowdh ary/priced- in.git  
cd priced -in  
```  
2.Install dependencies:  
 ```bash  
 npm install  
 ```  
3.Set up OpenAI credentials:  
 ```
 export OPENAI_ API_KEY="y our-api-key- here"  
 ```  

### Execution  
#### Manual Run  
Run the agent manually:  
```
npm start  
```  

#### Automated Run (GitHub Actions)  
1.Fork the repository  
2.Go to Settings > Secrets and Variables > Actions  
3.Add a new secret named: `OPEN AI_API_KEY`, value: your OpenAPI key  
4.The agent will run automatically once per hour  

## ❗ Citation  
No citation provid ed  

---  
*Note: This project is for educational purpose s only. Trading carries significant risks.*