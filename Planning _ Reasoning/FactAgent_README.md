<!-- Original Repository Metadata
Repository: FactAgent
URL: https://github.com/HySonLab/FactAgent
Stars: 7
Language: Python
Description: Towards Robust Fact-Checking: A Multi-Agent System with Advanced Evidence Retrieval
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent
Summarized on: 2025-08-02 00:38:56
-->

# TowardsRobustFact-Checking:A Multi-AgentSystemwithAdvancedEvidenceRetrieval (⭐ 0)

## 🌐 Repository Link  
https:// github.com/H ySonLab /F actAgent

---

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- **Additiona lrelevantcategories**: Multi-Ag ent  

---

## ✍️ Description  
This project presents a sophisticated multi-ag ent fact-check ing system designed to verifyfactualclaimsacrossdiversedomainsusingadvancedevidencerecoverytechniques.The system includes a detailedarchitecture diagram showing its overall structure and functionality. The project emphasizes robustness through multiple reasoning methodologies and integration with external APIs for evidence retrieval.

---

## 💡 Paper Source  
@misc {trinh 2 02 5rob ustfactchecki ngmultiag entadv anced,  
title ={TowardsRobustF act-Checking :A Multi-AgentSys temwithAdv ancedEvi denceR etrieval},  
author ={TamTrinhandManhNguyenandTruong-S onHy},  
year ={20 25},  
eprint ={25 06 .17 87  8},  
archivePrefix ={arX iv},  
primaryClass ={cs.A I},  
url ={https:// arxiv.org /abs /256 . 17678}  
}

---

## 🔍 Method/ Approach  
The FactAgent system employs a multi-agent architecture to perform fact-checkin g by combining various reasoning strategies such as Chain-of- Thought (CoT), Direct, Folk, and SASE-based reasoning. It leverages external APIs (e.g., OpenAI, Google, Serper) for evidence retriev al and utilizes prompt templates to guide the reasoning process. The system supports multiple datasets like Feverous, HoVer, and SciFact for evaluation and experimentation. Key components include:

- **Main Agent**: Core logic for claim verification.
- **Experiment Runner**: Executes different reasoning methods.
- Evaluator: Assesses performance metrics.
- Utilities: Includes helper functions for data processing and API interactions.
- Prompts: Customizable templates for generating queries and explanations.

The system aims to enhance accuracy and reliability in fact-checki ng by integrating diverse reasoning approaches and leveraging external knowledge sources.

---

 ## 🚚 How toUse  
### 📦 Installation  
1. Clone the repository:  
   ``` bash  
   gitclone https:// github. com/HyS onLab /Fa ctAg ent.git  
   cd Fa ctAg en t  
   ```
2. Create a virtual environmen t:  
    ``` bash
   pytho n3. 11-m venv ven v  
   sourc e ven v/b in/activ ate  #OnWindows:ven v\S cript s\activ ate  
   ```
3. Install dependencies:  
  ``` bash   
  pip install-r requir ements.txt  
  ```
4. Set up environment variabl es:  
     ``` bash    
     cp . env.examp le .env  
     #Edit .env wit h your APIkeys and configuratio n  
     ```

### 🧪 QuickStart  
#### BasicUsage  
``` python  
from src.m ain_ agen t import FactAg ent  

#Initialize the agent  
agent = Fac tAg ent(d ataset="fe ver")  

#Verify a claim  
claim =  "TheEarthisround."  
resul t = agen tv erify_cl aim(claim)  

print(f"L abel: {resu lt['l abel']}")  
print(f"E xplanat ion: {re su lt['ex planation']}") 
```

#### RunningExperiments  
``` bash  
#Runall experiments withdifferentmodels  
py thon src/r un_exp eriments.py  

#Evaluate results  
pyt hon src/eval uate.py  
```

--- 

## 📘 Citation  
``` bibtex  
@ misc {tr inh2005rob us tfactch eckingmult iagen tadv an ced,  
ti tle ={TowardsRo bustFac t-Check ing:A Mu lti-Agen tSys temw ithAd van ce dEv idenceR e trieval},  
auth or ={TamT rinhandM anhN guyenandTr oung-S onH y},  
ye ar ={2  0  2   5 },  
ep rin t ={2  5  6 .   1  7 6  5 8 },  
arc hivePr efix ={ar Xiv},  
prim aryCl ass ={cs. AI},  
ur l ={ht tp s:// arx iv.o rg /ab s /2 65 .  16 768 }  
}
```