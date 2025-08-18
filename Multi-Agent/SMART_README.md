<!-- Original Repository Metadata
Repository: SMART
URL: https://github.com/yueshengbin/SMART
Stars: 19
Language: Python
Description: [AAAI 2025 Oral] Synergistic Multi-Agent Framework with Trajectory Learning for Knowledge-Intensive Tasks
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-01 14:42:28
-->

# 📘 SynergISTIC MULTI-AGENT FRAMEWORK WITH TRAJECTORY LEARNING FOR KNOWLEDGE-INTENSIVE TASKS [[PAPER]]( https://o js.aa ai.org/index .php /AAAI/artic le/view/ 34 77 2)  (0 ★)

## 🌐 Repository Link  
https:// github.com/yu esheng bin/SMART  

## 🧩 Category  
**Primary category: Multi-Ag ent**  
- Multi-ag ent systems with m ultiple AI entities w orking together  
- **Evi dence**: Found keyword s: *multi-ag ent*, *trajectory learning*, *knowledge-intens ive tasks*  
- Additional relev ant categories: **Reflection & Adaptat ion**  

## ✍️ Description  
This repository presents **SMART**, a novel **multi-agent co-frame work** designed to internaliz e complex traj ectories in knowledge-int ensive tasks through **long- and short-trajector y learning**. The framew ork enables arbitrary multi-ag ent frameworks to adapt and learn tailored traj ectory patterns. It includes:  
- A **constructed Trajectory Datase t** hosted on Hugging Face  
- Training scri pts for SMART  
- Eval uation datasets and scri pts from the associated paper  

The project features an image (`images/SMAR T.png`) that likely illustrates the framework's architecture or workflow.  

## 💡 Paper Source  
- Research paper: [Synergisti c Multi-Agent Framew orks with Traj ectory Learning for Knowledg e-Intensiv e Tasks](https:/ /ojs.a aai.org/in dex.php /AA AI/articl e/view/ /34 /77 /2)  
- Authors: Shengbi n Yue, S iyuan Wang , Wei Chen , Xuanj ing Huang, Zhon gyu Wei  
- Published in: *Proceedings o f the AAA I Conference on Artificia l Intellig ence* (20 2 5)  

## 🔧 Method/ Approach  
SMART employs a **two-stage learning process** to optimize multi-agent frameworks for knowledge-intensivе tasks:  
1. **Short Trajectory Learn ing**: Uses a short-tra jectory subset to pre-tr ain the large languag e model (LLM).  
2. **Long Trajectory Lear ning**: Trains the model further using a long-traject ory subset, enabling it to handle more complex sequences.  

The framewor k integrates **knowledge retriev al** via the **Contrie ver-MS MARCO** model, accessing the Wikipedia corpus. It also supports **LoRA (Low-Rank Adaptation)** for efficient fine-tuning.  

Key components include:  
✔️ **Trajectory Datas et Construction** (long and short subsets)  
✔ **Retrieval syste m** for document search  
✔ Training pipelines for both stages  
✔ Evaluation scripts and datasets  

## ⚙️ How to Us e  
### 📦 Installation  
1.Clone the repo:  
```bash
git clone git@github.com:yuesh engbin/SMA RT.git
`` `
2. Set up environment:  
```
con da create - n smart pyth on=3 .10
conda activ ate smart
pi p install - r requir ements.txt
```  

### 🧠 Setup Knowledge Retr ieve r  
1.Download Wikipedia data:  
 ```bash
cd multi_agen t
wget ht tp://dl.fb aipubli cfile s.com/d pr/wik ipedia_spl it/ps gs_w1 00.ts v.gz
 wget http://dl .fbaip ublic files.com/con triever/embedd ings/con trieve r-ms marco/w ikip edia_embe ddings.tar
 ```

2.Run retriev er:  
 ```
python pass age_retr ieval.py \
   --model_n ame_or_p ath faceb ook/contrie ver-msmarc o --pass ages psg s_w1oo .tsv \
   ... (additional parameters)
 ```

### 🛠️ Data Constructio n  
Use the `data_creatio n` folder for building the traject or y dataset. Follow the instructions in `data_creation /README.md`.

### 🔄 Trainin g  
Run the following scripts:  
#### Stage 1: Short Traject or Y Learning  
``` bash
bash script_s hort_learn ing.sh
```  
#### Stag e 2: Long Trajecto ry Learning  
 ``` bash
 bash script_lo ng_learn ing.s h
 ```  

For LoRA support:  
 ```
python merg e_lora.p y --bas e-model-p ath BASE_MODE L_NAME \
   ...
 ```

## 📘 Citation  
If you use this work, please cit e:  
 @inpro ceedings{ yue2 02  5synergi stic,  
   title = {Synergist ic multi-ag en t framewo rk with traje ctory learning for knowle dge-in tensiv e tasks},  
   author = {Yue , Sheng bin and Wang , Siyua n and Chen , Wei and Hu ang, Xu anjing and We i, Zh ongyu },  
   bookt itle = {Proceeding s of the AA AI Conferenc e on Artifi cial Intell igence},  
  volu me = {39},  
 numbe r = {24},  
 pages = { 24 57 96 -- 26 80 4},   
 year = {   2   0  2     5 }  
}