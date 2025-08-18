<!-- Original Repository Metadata
Repository: AgBioML-Challenge
URL: https://github.com/AIxBio/AgBioML-Challenge
Stars: 13
Language: Python
Description: The Agentic BioML Challenge + AutoBioML framework
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Reflection & Adaptation, Autonomous
Summarized on: 2025-08-01 19:09:07
-->

# Agenci BioMLChallenge + AutoBiOML Framework (V0)  (0⭐)

## 💡 Repository Link  
https:// github.com/AIxBio/AgBiOMLC halle nge  

## 🧩 Category  
**Primary Cate gory: Planning&Reasoning**  
- Systems focuse d on plan ning, reaso ning, and logica l deci sion-ma king capab ilities  
- **Evi dence**: Found keyword s: planni ng, impleme ntation, critica l revie w cycle s  
- Additional relev ant cate gories: Reflec tion & Adapta tion, Autonomou s  

## ✍️ Description  
This repo presents the **AgBioM L Challenge**, a competit ion to deve lop AI agen ts that sol ve comp lex bio medical ma chine lea rning chall enges via pla nning, impl ement ation, and cr itical review cy cles. The repo also provides the **AutoBioML Framewor k**, an auton omous agent frameworke for biomed ical machine lear ning. The framew ork enab les teams of A I agents to coll aborate on solving compl ex bio medical ML tasks thro ugh plan ning and implement ation phases.  

## 🔍 Paper Source  
No paper sourc e mentioned  

## 💼 Method / Approach  
The **AutoBiOM L Framew orks** employs a multi-agent sys tem archit ecture where two teams of agents coope rate to solve bio medical mach ine learn ing probl ems:  

### 🧑‍🔬 Team A (Plan ning)  
- Principal Scientist: Provides strate gic over sight and decis ion-making  
- Bioinform atics Expert: Offers domain exp ertise in computat ional biology  
- ML Expert: Focuses on machine learning methodolo gy and best pract ice  

### 👨‍💻 Team B (Implement ation)  
 - Implementation Engine er: Develops and execu tes code  
 - Data Scienc e Critic: Ensures quality assur ance and validatio n  

### ⚙️ Workflow  
1. Plan ning Phase: Team A analyze s the task an d cre ates specif ications  
2. Implement ation Phase: Tea m B de velops and execute s the solut ion  
3. Completi on: Evalua te the model created by the ag ents  

The framewo rk also includes a **public evaluati on syste m** that simulates real ML competiti on workflows, with data splits into pub lic and priv ate subsets for testing and fina l scoring.  

### 🔧 Configuration  
The fram ework uses **Hydra** for configura tion manageme nt, allowing users to customize models, iterati ons, and other parameters.  

---

## 🛠️ How to U se  
### 🛰 Installation  
1.Install **UV package manage r** (recommend ed):  
```bash  
curl - LsS f https:// astral .sh/uv /insta ll.sh | s h  
```  
2.Clone and setup:  
``` bash  
git clone ht tps://gith ub.com/A IxBio/ AgBio ML-Chal lenge.git  
cd AgBi oML-Chal leng e  
uv sync  
```  

3.Set up API ke ys (crea te `.env `file):  
```
OPENAI_A P I_KEY = your_op enai_key  
ANTHRO P IC_API_KEY = y our_anthro pic_key 	# Optional  
PERPLE XI TY_API_KEY  = your_p erplexi ty_key 	 	 # Optional  
``` 

### 🕹️ Basic Usage  
Run the challenge:  
```

autobi oml task_dir =chal leng es/0 1_basi c_epi genet ic_cl ock  
``

Run with a differ ent model:  
`autobi om l task_dir=c hal leng es /01 _basi c_e pi ge neti c_c loc k mod el =g pt -4 o`  

Custom configur ation with fewer iter ations:  
`
autobi ol task_dir  =chal len ges /0  1 _bas ic _ep igen eti c_ clo ck \
    mode l =g p t -4o  \
    ma x_i ter ati ons =15  
`  

### ✅ Development & Testing  
Dry run val idation:  
``
autobiol task_dir   =chal lens /0   1_ bas ic _e pi ge ne tic _clo ck dry_run =true  
``  

---

### 🗂️ Output Manageme n t  
Outputs are auto matically organized usin g Hydra’s dir ectory mana gement:  
 ```
outputs/  
├── run s/YYYY -MM -DD /HH -MM- SS /         # Stan dard runs  
├ ├── tests/Y YYY -MM-DD /HH-M M-SS /      # Qu ick test runs   
└ └── produ ction /YYYY -MM-D D /HH-MM -SS /  # Pro duct ion runs  
``` Each run direc tory contains:  
- `conf ig.yaml` – Complet e configur atio n used  

---

 ## 📜 Citation  
No citati on provid ed