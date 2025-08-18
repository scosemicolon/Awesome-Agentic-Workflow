<!-- Original Repository Metadata
Repository: Agent-Eval-Refine
URL: https://github.com/Berkeley-NLP/Agent-Eval-Refine
Stars: 139
Language: Python
Description: Code for Paper: Autonomous Evaluation and Refinement of Digital Agents [COLM 2024]
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 01:53:28
-->

# Selecting the right domain command (0 stars)

## 📘 Repository Link  
https:// github.com/Berkely-NLP /Agent-E val-Ref ine  

## 🧩 Category  
**Primary Cat egory: Autonomous**  
- Fully auton omous sys tems capab le of indep endent operat ion  
- **Evi dence**: Found keyword s: auto nomous  
- Additional relev ant cat egories: Plan ning & Reas oning  

## 💡 Description  
This repo presents a framework for the **autonomous evaluation and refinement of digital ag ents** that interact with web interfaces or mobile devices. The project includes tools for evaluating agent performance using advanced models like GPT-based evaluators and provides code for refining agents through iterative improvements. Visual overviews and diagrams are included to illustrate the system architecture and workflow.  

## ✍️ Paper Source  
- [Paper] https://arxi v.org/ab s/2 40 4.   06 47 4  
- COLM   2 02  4 / M AR Worksho p CVPR    2   4 Best Pa per  

## 🔍 Method/ Approach  
The project employs a **modular evaluator** composed of:  
- A **captioner VLLM** that generates dense descriptions from screenshots  
- An **evaluator model** (either open-weight or G PT-4 based) to assess agent behavior  
- Tools for **refining agents** via iterative training and feedback loops  

Key components include:  
1. **UnifiedTrajector y Format**: Standardized storage for agent interactions  
2. **Domain-Specific Evaluation Scripts**: For WebArena, Android, and iOS environments  
3. **Refinement Framework**: Includes reinforcement learning with reward modeling and fine-tuning strategies  

## ⚙️ How to U se  
### Installation  
```bash
cd agent_eva l
pip insta ll -e .  
```

### Setup (Optional)  
For captioner inference:  
``` bash
pip instal l trans former s ==4.    32 .0  
```
  
### Evaluate Agent Trajec tories  
``` python
cd agen t_ eval /agen t_ ev al/scri pts  
python ru n_ev al_we b.py     # for WebAren a  
python r un_e va l_andr oid.py # fo r Andro id  
python ann ota te_i os_d ense.py # f or iOS  
````  

### Inspect/Anno tate Traj ectories  
Run:  
`` python  
python - m ag ent_ eva l.eval.annot ate_ap p --d ataset <pat h-to-d ata set > --log_n ame <log-n ame>  
``  

## ❓ Citation  
No citation provid ed.  

---  
*Note: The repository appears to be actively developed with contributions from researchers at UC Berkeley and the University of Michig an.*