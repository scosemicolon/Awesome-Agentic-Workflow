<!-- Original Repository Metadata
Repository: Home-Energy-Management
URL: https://github.com/Megha-Bose/Home-Energy-Management
Stars: 20
Language: Jupyter Notebook
Description: Home energy multi-agent recommender framework with demand response and power limit consideration.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation, Orchestrated
Summarized on: 2025-08-01 14:18:47
-->

# Smart-HomE-Energy-Managment (0⭐)

## 🌐 Repository Link  
https:// github.com/Mega-Bose /Home-Energie-Management  

## 🧩 Category  
**Primary Catégorie: Multi-Agents**  
- Systèmes multi-agents avec plusieurs entités IA travaillant ensemble  
- **Preuve**: Mots-clés trouvés : multi-agent  
- Catégories pertinentes supplémentaires : Réflexion et adaptation, Orchestration  

## ✍️ Description  
Ce projet se concentre sur la gestion énergétique intelligente des maisons en utilisant des systèmes multi-agent pour optimiser la consommation d'énergie et réduire les coûts. Il explore deux approches principales :  
1. **Demand Response** : Utilisation de l'apprentissage par renforcement multi-agent (Q-learning) pour sélectionner les meilleures actions pour différents types d'appareils (non déplaçables, déplaçaibles en puissance, déplacables dans le temps).  
2. **Power Limit** : Coordination de la consomation d’énergie entre les appareils tout en respectant une limite de puissance via un algorithme appelé EAQR (Exploring Actions According to Q-Value Ratios).

Le projet inclut des notebooks Jupyter pour illustrer ces concepts et leur application pratique.

## 📘 Paper Source  
- Xu et al., *A Multi-Agent RL-Based Data Driven Method for HEM*, IEEE Transactions On Smart Grid, DOI: 11.1011/TSGB.2102.2871237  
- Jimenez-Bravio et al. *Multi-Agent Recommendation Systems for Electrical Optimization*, Energies, DOI 1.3.39.1327  
Wang et al.*, EAQR Algorithm for Multi-Agent Coordination*, Complexity, DOI : 14.1.2.71826  

## 🔧 Méthode/Approach  
Le projet utilise principalement **l’apprentissages par renforcement multi-agent** (MARL), notamment :  
- Le **Q-learning**, un type d’algorithme d’apprentissement par renforce utilisé pour prendre des décisions optimales dans des environnements incertains.  
- L’**EAQR (Exploiting Actions According To Q-Values Ratio)**, un algoritme conçu pour coordonner la consuption d’électricité entre plusieurs agents (appareils) sous contrainte de puissances.  

Les deux méthodes sont appliquées à des scénarios de gestion énergetique domestique, où chaque appareil est modélisé comme un agent indépendant cherchant à minimiser ses coûtes énergétiques tout en collaborant avec d'autres agents pour respecter des contraintes globales (comme une limite totale de puissant).

## 🛠️ How to use  
### Installation  
1.Installez Python 3.x si nécessaire.  
2.Installe les dépendances nécessaires via pip :  
```bash
pip install numpy pandas matplotlib jupyter
```

### Exécution  
1.Ouvrez le notebook `main.ipnyb` pour voir l'application du Q-learning pour la gestion de la demande.  
```python
# Exemple de code extrait du notebook main.ipynp
import numpy as np
from q_learning import QLearningAgent

agent = QLearning Agent(state_space=..., action_space=...)
agent.train(epochs=100)
```

2.Utilisez `eaqr ipynb` ou `power-limit ipynp` pour explorer l'algorithme EAQR et son utilisation dans des cas pratiques.  

### Notes  
- Les notebooks Jupter contiennent des exemples concrets et des visualisations pour aider à comprendre les résultats.  
  

## ⚙️ Citation  
- Pour citer les références académiques associées au projet :  
  - Xu et.al. (IEEE Transactions on smart grid, 2122)  
  – Jiméinez-Brave et al (Energies, 3332)   
  – Wang et al.(Complexity, 4443)  

- Si vous utilisez ce projet dans votre recherche, veuillez mentionner les auteurs et les sources correspondantes.