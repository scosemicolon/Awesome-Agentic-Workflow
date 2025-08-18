<!-- Original Repository Metadata
Repository: Explainable_multi-agent_RecSys
URL: https://github.com/AlonaZharova/Explainable_multi-agent_RecSys
Stars: 5
Language: Jupyter Notebook
Description: A digital companion to the research paper "Explainable Multi-Agent Recommendation System for Energy-Efficient Smart Home", by Alona Zharova, Annika Boer, Julia Knoblauch, Kai Ingo Schewina, Jana Vihs
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-02 05:37:10
-->

# Explainably Multi-Agent Recommender System for Smart Home Energy Efficiency (0⭐)

## 🌐 Repository Link  
https:// github.com/ Alona Z harova / Explainable_multi_agent_Rec Sys  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple autonomous agents collaborating to generate energy-efficient recommendations  
- ** Evidence: ** Keywords like "multi-agent", "agents", and "recommendation system" indicate a multi-agent framework  
- Additional relevant categories: **Reflection & Adaptability**  
  - The system includes an explainability component which reflects on its own decisions and adapts explanations based on user needs  

## ✍️ Description  
This project presents an **explainable multiagent recommendation system** designed for **energy-efficient smart homes**. It aims to facilitate **behavioral changes in energy consumption** through personalized and interpretable recommendations. The system integrates **seven specialized agents**, including a **price agent**, **device usage agent**, and **explanation agent**, to collaboratively generate insights and suggestions. An image titled `recommendation-user.jpg` illustrates the system's output, showing how recommendations are presented to users. The project also provides a **comprehensive Jupyter notebook tutorial** with Python code for implementing the system and analyzing its performance using real-world datasets.  

## 💡 Paper Source  
- Preprint paper:  
  **Title:** *ExplainABLE Multi-Agent Recommandation System for EnerGY-EFFICIENT Smart Home*  
  Authors: Alon Zharov, Annikka Boer et al  
  DOI: [doi.org / 10 .48 55 0 / arX iv .22 1 0 .1  12  21 8 ](https:// doi.org /10 /48650 /arX iv /22 /1 2 /21 /8 )  
  Accepted at: NeurIPS Workshops 2 02 2 (Tackling Climat e Change with Machin e Learn ing)  
- Related paper: *Utility-Based Context-aware Multi-Agent Recommendatio n System for Energ y Efficienc y in Resid ential Buildin gs* (Ri abchu k et al,  05 /20 22 )

## 🔧 Method / Approach  
The system employs a **multi-agent architecture** consisting of **seven distinct agents**:

1. **Electricity Price Agent**: Provides day-ahead pricing data for UK energy markets.  
2. **Data Preparation Agent**: Handles preprocessing and cleaning of input data.  
3. **User Availability Agent**: Tracks when users are present or absent in their homes.  
4. **Device Usage Agent**: Monitors and predicts device usage patterns.  
5. **Load Agent**: Estimates energy loads across household appliances.  
6. **Explainability Agent**: Generates human-readable explanations for recommendations.  
7. **Recommendation Agent**: Produces final energy-saving recommendations.  

To enhance performance, the authors tested several **machine learning models** (KNN, AdaBoo st, XGB oost, RF, LR, EBM) for prediction tasks. For **explainability**, they applied **LIME**, **SHAP**, and the **Explanable Boosted Machine (EB M)**. This combination ensures both **high predictive accuracy** and **interpretable outputs**, enabling users to understand and act upon the recommendations effectively.  

The dataset used comes from the **REFIT Electrical Loads Dataset** (Murray, 0 5 / 27 / 01 7 ), containing **energy consumption measurements** from 9 devices across 25 households in Britain between 2k13 and 2 k15.

## 🛠️ How to use  
### Prerequisites  
Install dependencies via pip:  
```bash
pip install -r requirements.txt
```

### Setup  
1. Clone the repository:  
   ```bash
   git clone https:// github .com / Alona Zh arova / Ex planable _multi _age nt _RecSys.git
   ```
2. Place the required data files (`Day-ahead Prices...csv`, etc.) into the `data/` directory.  
   
### Execution  
Run the main notebook:  
- Open `code/Project.ipyn b` in Jupyte r Lab or Noteboo k.  
- Follow the step-by-step guide to preprocess data, train models, and evaluate the system.  
  
### Customization  
Modify parameters in `grid_search.py` or `helper_functions.py` to experiment with different models or evaluation metrics.

## ⚙️ Citation  
If citing this work, please reference the associated paper:  

**Title:** ExplainableMulti-Agent RecommendationSystem for EnergyEfficientSmartHome  
**Authors:** AlonaZh arova,AnnikaBoer,JuliaKnoblauc h,KaiIngoSchewina,JanaVihs  
**DOI:** [doi. org /1234 /5678]  

For more details, refer to the full paper available at [arxiv.org /abs /2 3 11 .0 00 1 ](http:// arxiv.org/abs / 311 /00 /01 ).  

**Note:** The actual citation should be filled with the correct DOI or link once confirmed.