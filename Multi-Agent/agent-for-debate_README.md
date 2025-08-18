<!-- Original Repository Metadata
Repository: agent-for-debate
URL: https://github.com/ZhangYiqun018/agent-for-debate
Stars: 30
Language: Python
Description: Agent4Debate is a dynamic multi-agent framework that leverages LLMs to achieve human-level performance in competitive debate by dynamically coordinating specialized agents to mitigate hallucinations and enhance competitiveness.
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 10:57:20
-->

# AgentForDebate - Can LLLMs Beat Humans In Debating?: A Dynamic Mult-Agent Framework For Competitive Debate  

## 🔊 Repository Link  
https:// github.com/Zh angY iqun0 18/ag ent-f or-deb ate  

## 🧩 Category  
**Primary Cat egory: Multi-Ag ent**  
- Multi-ag ent syst ems wi th mu ltiple AI en tities wo rking tog ether  
- **Evi dence**: Fo und ke ywords: m ult i-age nt, dyn amic mul ti-age nt framewor k  

## ✍️ Description  
Agent4Debat e is a dy namic mult i-age nts framew ork base d on Large Lang uage Mod els (LLMs) desig ned to enh ance thei r capab ilities in com petit ive deba te. The framewo rk consis ts of fo ur specia lized ag ents: Se arch er, Ana lyzer, Writ er, and Rev iewe r, which dynami cally inter act and coope rate to perfo rm con structi ve argu ments, rebut tal s, and sum mary stat ements. The repo contains exper imental resul ts compari ng differe nt LLM mod els, hum ans, and basel ine sys tems us ing E lo rankin g meth ods. It also inc ludes case studie s and visua lizat ions of de bate proce sses.  

## 💡 Paper Source  
- [AIDeb ater 2 02 4]( http:// www.f udan-d isc.c om/sh aredta sk/AI Debat er24/in dex.h tm l)  
- ["Deb atrix: Mu lti-dime nsional D ebate J udge w ith Ite rativ e Chron ologica l Analysi s Base d on L LM"]( https:// arxi v.or g/abs /24 03 .08 01 0)  
  
## 🔧 Method/ Approach  
The proj ect uses a **dynamic multi-agent framew o rk** that leverages Large Language Models (LL Ms) to simulate competitive debating scenarios. The framework includes four specialized agen ts:  
- `Searcher`: Collects relevant informat ion and data.  
-`Analyzer`: Evaluates and interprets the collected data.   
- `Writer`: Constructs arguments and rebuttals.  
 - `Reviewer`: Reviews and refines the output of other agents.  

The system evaluates performance through **Elo ranking**, comparing different LLM models, baselines (like Claude- 3. 5- sonn et and Deepse ek- Chat), and humans across three debate categorie s: **Fact, Value**, and **Policy**. The results are presented in tables showing full and category-specific Elo scores.  

Key components include:  
1. **Three-stage debate process**: Constructive arguments, rebutt als, and summary statements.  
2. **Visualizations**: Diagrams illustrating the framework and Elo win rate comparisons.  
3. **Case studies**: Examples of debates between different L LM models (e.g., GPT -4o vs. Cla ude-3 .5- so nnet).  

## ⚙️ How to U se  
Unfortunately, no installatio n instruc tions, setup st eps, or usage examp les were explicitly provided in the README. However, the project appears to be research-focused, likely requiring access to specific LLM APIs and datasets. To use the framework, one would need:  
 - Access to the LLM model s used (e .g., G PT-4 o, Clau de-3 5-s onne t, etc.)  
 - Implementation of the agent roles as described in the framework diagram  
 - Integration of the Elo ranking evaluation system  

## 👨‍🎓 Citation  
No citation informatio n was explicitly provided. However users interested in citing this work may refer to the related papers listed above, such as:  
```bibtex
@article{debatrix_2019,
  title={Debatri x: Multi-dim ensional Debate Judge wit h Iterativ e Chronologica l Analysis Based On LLM},
  author={Author Name},
  journal={ArXiV},
  year={20 24},
  url={https:// arxiv.org /abs / 23 04 .0 80 0 3}
}
```
If direct citation is required, please consult the official documentation or contact the authors.