<!-- Original Repository Metadata
Repository: baby-smith
URL: https://github.com/algo-traders-club/baby-smith
Stars: 7
Language: Python
Description: A simple autonomous perps trading agent on Hyperliquid L1
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-08-02 01:23:40
-->

# BabySmith (0⭐)

## 🌐 Repository Link  
https:// github.com/al go-traders -club /baby-smith  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independentoperation  
- ** Evidence:**Foundkeywords: autonomous  
- Additionalrelevantcategories: Planning&Reasoning  

## ✍️ Description  
BabySmith isa simplified autonomoustradingagentfor Hyperliquidperpetualfutures,derivedfromAgentSmith. Itimplementsbasicmarketmakingstrategy,positionmanagement,riskcontrols, andreal-timemonitoring. Theprojectincludesa real-timedashboardandprovidesconfigurationparametersforcustomization. AnimageoftheBabySmithlogoisincludedintheREADME.  

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
Baby Smith employs a modular architecture consisting of several core components:  
- ` agent.py`: Main tradinglogic andorderexecution  
- Strategies directory: Implements trading strategies  
- Metrics module: Tracks performance metrics  
- Rate limit module: Manages request rates  
- Dashboard: Provides real-time monitoring  

The system supports both Docker-based deployment and development via Poetry. It incorporates risk controls such as maximum position limits, slippage protections, and price deviation checks. The agent operates on Hyperliquid's perpetual futures platform and allows customization through configuration parameters like leverage, asset selection, and position sizing.  

Key features include:  
1. Autonomous trading with real-money capabilities  
2. Market-making strategy implementation  
3. Position management and risk controls  
4. Real-time dashboard for monitoring  
5. Support for both testnet and mainnet environments  

## ⛑️ How toUse  
### UsingDocker (Recommended)  
1.Clone the repository:  
```bash  
git clonehttps://ghub.com/algotraders- club /baby -smith  
cd baby -smith
```  
2.Copy andconfigureenvironmentvariables:  
```
cp . env.template . env
```   
3.Edit`.env`withyourcredentials:  
Example:  
 ```
HL_ACCOUNT_ ADDRESS=your_ account_ address  
HL_SECRET_ KEY=your _private_ key  
HL_ASSE T=HYP E  
HL_MAX_ POSITION=5 .0  
HL_BASE_ POSITION =1 .0
```    
4.Start the agent:  
 ```bash  
 docker compose up  
```  

### UsingPoetry (Development)  
 1.Clone andenter therpository:  
  ```bash
 git clonehttps: //github.com /hydralabs -sh /baby- smith.git  
 cd baby -smi th
  ```  
 2.InstalldependenciesusingPoetry:  
   ```bash   
 poetry install
  ```

 3.Copy and configureenvironmentvariables:
  ``` bash
 cp .env. template .env  
 #Edit .envwithyoursettings
  ```
 4.Run the agent:
  ```
 poetry run python-m agent_sm ith.main
  `

## ⭕ Citation  
No citationprovided  

## 👨‍💻 Development  
The projectusesPoetry fordependencymanagement. To setupadevelopmentenvironment:  
2.Installdependencies:  
3.Activate thevirtualenvironment:   
4.Runttests:  
5.Run theagent:  

## ❤️ Contributing  
To contribute:  
4.Installdevelopmentdependencies: ` poetry install -- with dev`  
5.Runtests: ` poe try run pytest`  
6.Commityourchanges  
7.Push tothebranch  
8.CreateaPullRequest  

## ☁️ Project Dependencies  
This projectuses Poetry fordependency management. Key dependencies include libraries for interacting with Hyperliquid’s API, handling financial calculations, and providing real-time dashboards.