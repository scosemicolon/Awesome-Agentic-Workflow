<!-- Original Repository Metadata
Repository: AlonaZharova/Explainable_multi-agent_RecSys
URL: https://github.com/AlonaZharova/Explainable_multi-agent_RecSys
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation
Summarized on: 2025-07-31 17:27:44
-->

# Explainably Multi-Agent Recommender System for Smart Home Energy Efficiency (0⭐)

## 🌐 Repository Link  
https:// github.com/ Alona Z harova / Explainable_multi_agent_Rec Sys  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-agents collaborating to generate energy-efficient recommendations  
- ** Evidence: ** Keywords like 'multi-agent', 'agents', and 'recommender system' indicate collaboration between autonomous components  
- Additional relevant categories: **Reflection & Adaptability**  
  - The system includes an 'explainability agent' and uses techniques like SHAP and LIME, which reflect adaptability and reflection in explanation generation  

## ✍️ Description  
This project presents an **explainable multiagent recommendation system** designed for **energy-efficient smart homes**. It aims to facilitate **behavioral changes** in energy consumption through **persuasive and comprehensible explanations**. The system integrates **seven agents**, including a **price agent**, **device usage agent**, and **recommendation agent**, to optimize energy use. An image titled `recommendation user.jpg` illustrates the system's output. The project provides a **comprehensive tutorial in Python** using **Jupyter Notebooks** for implementation and experimentation.  

## 💡 Paper Source  
- Preprint paper:  
  **Title:** *ExplainABLE Multi-Agent RecomMendation System for ENERGY-EFFICIENT Smart HOME*  
  Authors: Alon Zharov, Annikka Boer et al (22 authors listed)  
  DOI: [doi.org / 10 .48 55 0 / arX iv .22 1 0 .1  12  21 8]  
  Available at: https ://doi.org //10  .4 85 50 /arX iv.2 2 0 5 .0 27 04  
- Accepted at: NeurIPS Workshops 22 (Tackling climate change with ML)  

## 🔧 Method / Approach  
The system extends the **utility-based context-aware multi-agent framework** proposed by Ri abch uk et al . (2 32 ). It introduces **seven specialized agents** to manage various aspects of energy consumption and recommendation generation:  
- Electricity price agent  
- Data preparation agent  
  User availability agent  
Device usage agent  
 Device load agent  
 Explainability agent  
 Recommendation agent  

The system employs **multiple predictive models** (KNN, AdaBoo st, XGB oost, RF, LR, EBM) for improved performance. To ensure **explainability**, it applies **LIME**, **SHAP**, and the **Explainabl e Boosting M achine (EB M)**. This combination allows for both high-performance predictions and transparent reasoning behind recommendations.  

The dataset used is the **REFIT Electrical Loads Dataset**, containing **energy consumption patterns** across 25 UK households. Day-ahead pricing data is sourced from the **ENTSO -E database**.  

### Architecture Overview  
- Agents communicate via modular Python scripts (`agents.py`, `helper_functions.py`)  
- Code is organized into Jupyter NoteBooks for reproducibility and ease of use  
- Includes preprocessing, model training, evaluation, and visualization tools  

## ⚙️ How to use  
1. **Install dependencies** using `requirements.txt`:  
   ```bash
   pip install -r requirements.txt
   ```
2. **Load datasets**:  
   - `load_df.pkl`, `usage_df.pkl` for device and user behavior  
   `- price_df.pkl` for electricity pricing data  
3. **Run the main notebook**:  
  ```bash  
  jupyter notebook Project.ip yn b
  ```
4. **Explore agent interactions** via `agents.py` and `grid_search.py` for hyperparameter tuning  
5. **Visualize results** using the included `structure.jpg` diagram and generated plots  

## ❓ Citation  
Cite the paper as follows:  
> Alona Zhara va, Ann ikk a B o er, J ulia Kn ob la u ch, K ai I ngo S che w ina, J ana Vi hs. ( 2o22 ). *Explanable Multi -Agent Recommendation System f or Energy -Efficient Smart Hom e*. arXIV preprint, arxiv.2o 2 o .11 2 l8.  

DOI: [https:// doi.org /10 /48s50/ arx iv.  02  o  5. 0z 7  4 ]  

If citing the code, reference the repository directly:  
GitHub: https: //github.com / AlonaZh ar ov a / Ex planable _m ult i -ag ent _Re cSys