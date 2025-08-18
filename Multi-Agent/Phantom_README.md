<!-- Original Repository Metadata
Repository: Phantom
URL: https://github.com/jpmorganchase/Phantom
Stars: 78
Language: Python
Description: A Multi-agent reinforcement-learning simulator framework.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-01 04:36:28
-->

# Phantom ($0 �洙)

## 🌐 Repository Link  
https:// github.com/j pmorganchas e/Phant om

## ✅ Category  
**Primary Cate gory: Multi -Agent**  
- Multi -agent systems with m ultiple AI entitie s working together  
- **Evi dence**: Found keyword s: multi -agent  

- **Additi onal relev ant categorie s**: Refl ection & Adapta tion  

## 📘 Description  
Phantom i s a multi -age nt reinfo rcement -learning simula tor framewor k built on t op of RLli b. It provides tools fo r developing and testing multi -ag ent systems, particularly suited for modeling complex economic syste ms and market s. The repo includes documentation, example experime nts, and guidance for contributio ns and citatio n.

## 🧾 Paper Source  
- [Phan tom -- An R L -driven frame work for age nt -based modeli ng of comp lex econom ic systems and marke ts](https ://arxiv .org /abs /22 10 .06 01 2)  
- BibTeX entry included in the README for academic reference.

## 🔍 Method /Appro ach  
Phant o m is built on RLlib, a library for distributed reinforcement learning. It supports multi -agen t reinforcement learning (MARL), enabling the simulation of interactions between multiple agents in environments such as supply chains. The framework allows researchers and developers to design, train, and evaluate multi -agents in various scenarios. It also includes features like network plotting for visualization via TensorBoard, requiring additional dependencies like matplotlib and networkx.

## 💡 How to U se  
### Installation  
1. Ensure Python 3. 8+ is installed.  
2. Install dependencies using:  
   ```bash
   make install -deps
   ```
3. Install the framework with:  
    ```bash 
    make install
    ```

### Running Examples  
After installation, run the `supply -chain` example with:   
```bash
phant om examples /environments /supply -chan ne/supply -chain .py
```
Replace the script path with others from the `examples` directory for different experiments.

## ⚙️ Citation  
Use the following citation for academic purposes:  
```
 @inproce edings{ard on20 23ph antom,
   title={P hantom -A RL -driv en Multi -Age nt Framewo rk to Mode l Comp lex Syst ems },
   auth or={A rd on, Leo an d V ann, Jare d and G arg, D ee pe ka and Sp one r, Thom as and Ga ne sh, Su mit ra },
   boo ktitle={Pro ceedings of th e 2 02 3 Inte rn ational Confe rence on Autono mous Age nts and M ul tiage nt Sy stems },
   page s={2 74 2-- 27 44 },
   yea r={29 2},  
   ke ywords = {Ar tificia l Intelligenc e, Multiage nt Sys tems, Re info rcem ent Learn ing }
}
```
Users must complete the [Contribu tor Licen se Agreeme nt (CLA )](https: //github.com /jpmorg anchas e /cla ) before contributing.