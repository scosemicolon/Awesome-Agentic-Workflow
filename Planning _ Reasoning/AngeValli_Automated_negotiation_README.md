<!-- Original Repository Metadata
Repository: AngeValli/Automated_negotiation
URL: https://github.com/AngeValli/Automated_negotiation
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Reflection & Adaptation, Autonomous
Summarized on: 2025-07-31 17:57:34
-->

# Automated_negotiation (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/ AngeVall i/Automate d_negotia tion  

## 🧩 Category  
**Primary Categor y: Planning and Reasoning**  
- Systems focus ed on plan ning, reas oning, and logica l deci sion-ma king capab ilities  
- **Additio nal relev ant categorie s**: Reflec tion & Adapta tion, Autonomo us  

## ✍️ Description  
This repo presents an agen ts-based automa ted negotia tion simula tion using the Python libra ry NegMAS. The proje ct aims to enable two autono mous agents to reach an agree ment that max imizes their respec tive utilit ies. The archite cture fol lows the BO A (Bid ding-Oppone nt-Accep tance) framewor k from Baars lag et al. (20 16). The repo includes a diag ram illustrat ing the neg otiation st eps and provides ins tructions for instal ling the requir ed dependenc ies.

## 📘 Paper Source  
- [Baars lag & al.](https ://link .spring er.com /book /10 .10 07 /97 8- 3-  31   9- 28 24 3 -5 ) – Book on multi-ag ent sys tems and neg otiatio n  
- Hindri ks & al.(20   08) – Opponent modellin g in auto mated multi-is sue nego tiation using Bay esian learn ing  
- Baarsl ag & al .(20     15) – Gaussian proces s regres sion for oppo nent mod elling  

## 💡 Method/ Approach  
The project uses Bayesian learning to model the opponent’s utility, leveraging historical data through Gaussian Process Regression. Key components include:  
- Opponent Modelling: Uses Bayesian methods to predict future actions based on past proposals.  
- Offer Strategy: Computes concessions based on Nash equilibrium, aiming to maximize the product utility of both agents.  
  - Best utility calculation per round  
  – Nash equilibrium comparison with previous offers  
  — Offers made at equal distances from utility thresholds  
- Acceptance Strategy: Decisions are based on utility thresholds and time constraints:  
  • Accept if utility exceeds 9 (early acceptance)  
  · Accept if the last proposal meets a lower threshold (accept last offer)  
   – Accept if time passes a threshold and no better offers are predicted  

The architecture involves a sequence of bidding, opponent evaluation, and acceptance phases, illustrated via a diagram (`architecture.jpg`).

## 🛠️ How to U se  
To use the project:  
1. Install the required version (0. 7. 0) of `negmas`:  
```bash
pip install negmas==0.   7 .0
```
2. Ensure all dependencies are installed by running:  
``` bash
pip insta ll - r requiremen ts.txt
```

## 🎓 Citation  
No citation provid ed.