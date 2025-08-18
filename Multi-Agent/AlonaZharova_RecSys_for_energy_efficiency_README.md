<!-- Original Repository Metadata
Repository: AlonaZharova/RecSys_for_energy_efficiency
URL: https://github.com/AlonaZharova/RecSys_for_energy_efficiency
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-07-31 17:29:00
-->

# Utility-Based Context-Awarded Multi-Agent Recommender System for Residential Energy Efficiency (0⭐)

## 🌐 Repository Link  
https:// github.com/ AlonaZharaov/ RecSys_for_energysfficiency  

## 🧩 Category  
**Primary category: Multi-agent Systems**  
- Multi-Agent Architecture with specialized agents handling different tasks like pricing, activity prediction, and recommendation generation  
- **Key Evidence**: Keywords such as "multi-agent" and the presence of agent-specific notebooks (`Activity_Agent`, `Price_Agent` etc.) indicate a distributed system design  

## ✍️ Description  
This project presents a **utility-based context aware multi-agent recommender** system designed to enhance **energy efficiency in residential settings** through **load shifting**. It leverages **device usage patterns**, **user availability**, and **hourly electricity prices** to generate personalized recommendations for reducing energy costs. A diagram titled *agents.jpg* illustrates the multi-agents architecture, highlighting the modular nature of the system.  

## 🔎 Paper Source  
- Valentyna Riabychuk et al. (22nd May 22), *"Utility-BasedContext-AwareMulti-AgentRecommendationSystemforEnergyEfficiencyinResidentialBuildings"*  
  - [arxiv.org/abs/221502104](https:/doi.org /10 48650 /arX iv 2120 02 70 1)  

## 💡 Method/ Approach  
The system employs a **multi-agent architecture** where each agent performs specific functions:  
- `Load_Agent`: Processes device usage data  
-`Price_A gent`: Retrieves and processes day-ahead electricity prices  
- 'Usage_Agent': Predicts device usage probabilities  
- ‘Activity_A gent’: Models user availability  
-‘Recommendation_Agent’: Generates energy-efficient recommendations based on contextual factors  

The system integrates **contextual awareness** by incorporating **hour-by-hour electricity prices**, **device load profiles**, and user behavior patterns. It calculates **potential energy savings** by comparing costs with and **without** recommendations.  

Key features include:  
1. **User Availability Modeling**: Uses statistical methods to predict when users are likely to be at home  
2. **Device Usage Probability Estimation**: Determines likelihood of device operation on a specific day  
3. **Cost Optimization**: Accounts for both initial and ongoing energy costs across multiple hours of device usage  

## ⚙️ How toUse  
### Prerequisites  
Ensure you have the following installed:  
```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

### Setup Steps  
1.Download the REFIt dataset from:  
   [https:// www.doi org/15 12 9/ 9ab 14 b0 e-1 9ac -42 17 9- 93 8f -27 f6 43 07 8cec](https ://www.d oi.org / 15 /12 /9 /9ab /14 /b0 /e -1 /9ac /42 /79 / 9 /3 /8f /27 /f6 /43 /07 /8cec)  

2. Place the downloaded `.cs` files in the `./data` directory  
3.Run the preparation notebook: `Preparation_Agent ipynb` to process the data  

### Key Commands  
- Run `Evaluation_Agent. ipynj` to assess the effectiveness of recommendations  
- Execute `Recommendation_agent.ipyn` to generate energy-saving suggestions  
- Visualize results using `agents.jpg` or the included plots  

## ❓ Citation  
Cite the paper as:  
> Valentyna R iabch uk, Leon H agel, F elix G ermaine , and A lona Z harova ( 2 0 23 ). "Utility-Based Contex t-Aware Mu lt i-A g ent Recommendat ion S ystem for E ner gy Effi ciency in Residen tial Bui ldings." arX iv:  2405 01 27 04  

If citing this repository, please reference the original paper. No direct citation for the repository itself was provided.