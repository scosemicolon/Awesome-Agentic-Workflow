<!-- Original Repository Metadata
Repository: MegaAgent
URL: https://github.com/Xtra-Computing/MegaAgent
Stars: 176
Language: Python
Description: [ACL 2025 Findings] MegaAgent: A Large-Scale Autonomous LLM-based Multi-Agent System Without Predefined SOPs https://arxiv.org/abs/2408.09955
Primary Category: Autonomous
All Categories: Autonomous, Multi-Agent
Summarized on: 2025-08-01 01:05:23
-->

# Mega Agent: ALarge-ScaleAutonomousLLM-basedMulti-AgentSystemWithoutPredefinedSOPs (⭐0)

## 🌐 Repository Link  
https:// github.com/Xtr a-Comput ing/MegaAg ent

## 💡 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomoussystemscapableofindependentoperation  
- **Evidenc e**:Foundkeywords: autonomous  
- Additionalrelevantcategories: Multi-Agent  

## 📘 Description  
MegaAg en t is a framewor k designed to manag e autonomou s **paralle l** $ O(logn) $ coope ration in **largesca le** L LM-powere d multi-ag ent syste ms, enable **dynamic agen t generatio n**, task aut o-spli ting, and enhan ced communicat ion without rely ing on **pred efined operatin g procedur es** (lik e human-writte n prom pts, which i s impossibl e for larg e numbe r of ag ents). The repo includes experime ntal resul ts across various tasks such as cod e genera tion, gam e play, and policy simulation.

## 🧾 Paper Source  
- [ArXiv Paper](https ://arxiv .org /abs /24 08 .09 95 5): [MegaA gent: A practica l framew ork for autonomou sc ooper ation in lar ge-scal e LL M agent sys tems](https: //arxiv.o rg /abs/ 241 0. 098 55 )

## 🔍 Method/ Approach  
The MegaAgent framework enables **autonomous parallel cooperation** among **large scale LLM agents** without predefined SOPs. Key features include:
- **Dynamic agent generation**: Agents are created on-the-fly based on task needs.
- **Task auto-split ting**: Tasks are automatically divided among agents for efficient execution.
- Enhanced communication protocols that facilitate coordination without explicit instruction.
- Support for **$ O(\log{n}) $** cooperative scaling, allowing efficient management of large numbers of agents.
- Integration with LLMs like GPT models for reasoning and decision-making.

The framework supports experimental evaluations across diverse domains including coding challenges (MBPP, HumanEval), mathematical problem solving (MATH, GSM- 8k), and complex simulations (National Policy Simulation).

## 🛠️ How toUse  
1. Clone the repository:  
```bash
git clone https:// github .com /Xtra -Comput ing /MegaAge nt
cd MegaAgent
```

2. Set up configuration:  
- Add your API keys to `config .py`.
- Modify the prompt according to your specific task.

3. Run the main script:  
Run `main .py` to execute the latest implementation. Output will be saved in the `files /` directory.

4. For examples:  
Navigate to the `examples /` folder to explore older versions and experiment with different scenarios like the Gob ang game or Travel Planner.

## ✅ Citation  
If you use this work, please cit e the paper:

```bibtex
@article {wang2 02 4megaage nt,
  titl e = {Megaage nt: A prac tical framewo rk for automon ou s coopera tion in large -scale LL M age nt syst ems },
  auth or = {Wang , Qia n and Wang , T ia nyu and Li , Qin bin and Li ang , Jing sheng and H e, Bins heng },
  journ al = {arX iv e-pr ints },
  pages = { arX iv --248 },
  yea r = {20 2  4 }
}
```