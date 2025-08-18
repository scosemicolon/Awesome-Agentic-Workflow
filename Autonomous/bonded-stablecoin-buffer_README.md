<!-- Original Repository Metadata
Repository: bonded-stablecoin-buffer
URL: https://github.com/byteball/bonded-stablecoin-buffer
Stars: 5
Language: JavaScript
Description: An Autonomous Agent that helps to buy T2 tokens of bonded stablecoins with minimum fee
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-02 04:54:53
-->

# AutonomousAgent for buyingT2 tokens via buffer (⭐0)

## 🌐 Repository Link  
https:// github.com/ byteball / bonded-stable coin-buffer  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Systems designed to operate independently without human intervention  
- ** Evidence:** Keywords like "autonomous agent", "bot", and "trigger" indicate automated decision-making and execution capabilities  

## ✍️ Description  
This project implements an autonomous agent (AA) that facilitates the purchase of **T2** tokens while maintaining transaction fees below a configurable threshold (e.g., 1%). It acts as a buffer mechanism allowing users to deposit funds in non-GBYTE currencies (like BTC, ETH) which are first converted to GBYTE via external services like simpleswap. The AA then converts these GBYTEs into T1 tokens, which are further converted into T3 tokens, ultimately delivering T2 to the end-user. The system includes a companion bot that monitors market conditions, calculates optimal purchase amounts, and triggers transactions automatically.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

### 🧠 Method/ Approach  
The system employs a multi-step process involving:  
1. **User Input Conversion**: Users provide funds in supported currencies (BTC/ETH/USDT), which are converted to **GBYTE** using external swap services.  
2. **Buffer Agent Execution**: A dedicated autonomous agent receives the converted GBYTE and executes multiple small trades on a curve (likely referring to a stablecoin curve) to minimize slippage and fees.  
3. **Fee Compensation Mechanism**: Additional GBYTE may be added to the agent to cover fees incurred during swaps, ensuring the final T2 token value remains close to the original deposit.  
4. **Bot Monitoring & Triggering**: A companion monitoring bot observes the curve’s state, computes expected outcomes, and initiates the AA when optimal conditions are met.  

The architecture relies on REST APIs for interaction, including endpoints for creating buffer agents, estimating compensation, and recording orders.  

---

## 🛠️ How toUse  
### Installation  
```bash  
yarn  
```  

### Testing  
``` bash  
yyn test  
```  
(Requires the [aa-testki t](https:/ /github.com / valyakin / aa-testkit) library.)  

### Running the Bot  
``` shell  
node run .js 2 > errlog  
```   
If database tables are missing:  
```shell  
node db_ import.js  
```   

The bot runs on port **8090** (testnet: 8190) and provides the following API endpoints:  
- `GET /api/create_ buffer`: Creates a new AA for the given user.  
- ```GET / api/get_expected_ compensation```: Estimates compensation for swap operations.  
```POST /api/ create_order```: Records a new swap order.  

---  

## ⚙️ Citation  
No citation information was provided in the repository.  

Note: This project appears to be part of a larger ecosystem related to **Obyte**, a blockchain platform focused on decentralized finance (DeFi) applications.