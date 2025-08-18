<!-- Original Repository Metadata
Repository: HMAW
URL: https://github.com/liuyvchi/HMAW
Stars: 14
Language: Python
Description: hierarchical multi-agent workflow for prompt optimazation
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 17:41:29
-->

# HMAN: Hierarchial Multi-AgentWorkflow for Prompt Optimizatio (0 stars)

## 🌐 Repository Link  
https:// github.com/li uyvchi /HMA W

## ✅ Category  
**Primary Cate gory: Multi-Age nt**  
- Multi-age nt syste ms with multiple A I entitie s working togethe r  
- **Evidenc e**: Found keyword s: multi-age nt  

## 📘 Description  
This repo implements the **Hierarchical Multi-Agent Workflow (HM AW)** for prompt optimizatio n in large languag e models (LMs). It uses a hierarchica l framewor k where multiple AI agents collaborate to optimize prompts, enhancing the performance of LM-based tasks. The workflow is illustrated in Figure 1, which shows the overall structure of the multi-ag ent system.  

## 💡 Paper Source  
- [Paper](https:/ /arxiv.or g/pd f/2 40 5. 2 02 52 )  
  - Title: *Towards Hierarchica.l Multi-Ag ent Workflo ws for Zero- Shot Prompt Optimiza tion*  
  -- Authors: Yuchi Liu, Jaskira t Singh, Wen Gao, Ali Pay ani, Liang Zhen g  
  --- Year:  24  
  ---- ArXiv ID:  arX iv:24 05 .20 25 2  
  ----- Primary Class: cs.C L  

## 🔧 Method/ Approach  
The HM AW framework employs a **hierarchica*l multi-agent workflow** to optimize prompt engineering for large language mod els. The system consists of multiple agents that collaboratively generate and refine prompts, enabling more effective interaction with LMs. Key components include:  
- A **prompt generator** that creates initial prompts based on task specifications.  
- An **evaluator** that assesses the quality of generated prompts and outputs.  
-- A **refiner** that iteratively improves prompts through feedback loops.  
The workflow supports zero-shot learning by allowing agents to adapt to new tasks without explicit training.  

The implementation leverages external LLMs such as `mixtra l` and `gp t3. 5` for agent roles, and provides tools for evaluating correctness and comparing different prompt strategies.  

### Technical Architecture  
- Uses Python with dependencies like `fire`, `numpy`, `openai`, and others.  
--- Includes scripts for dataset preparation, response generation (`eval_*.py`), and log management.  
---- Supports multiple datasets including `AT LAS`, `Education`, `Fed`, `CodeN et`, and`GSM8 K`.  

## ⚙️ How to U se  
### Installation  
1. Install required packages:  
```bash  
pip install  -r requireme nts.txt  
```  
2. For vLL M model support (e.g., Mixtr al):  
Follow the [v LL M documentation](ht tp s:// docs.v ll m.ai /en /st able /).  

### Setup  
Organize your data into the following structure:  
```
data/
├── Education/
├ ├── F ED/
├ └─ GSM8 K/
├─ ATLAS/
└── CodeN et/
log/
├──── compare_AT LAS_HMA W_base_mixt ral_gp t3 .5.json  
├── respon se_ATLAS _HMA_W_mix tral.json  
└── ...  
```  

### Usage  
1.Run prompt optimization for specific datasets:  
For example, for `ATLA S`:  
``` bash  
python eval_AT LAS.py  
```   
For `G SM`:  
 ```bash  
 python eval_c orrectn ess.py  
 ```  
2.Test comparisons across models and settings:  
 ``` bash  
 python eva l_compar e.py  
 ```

### Customization  
Modify prompting methods in `prompt er.py` for different strategies. Update filenames in `ev al_compare.py ` for testing under various configurations.  

 ## 📖 Citation  
If you use this work, please cite:  
 ```
 @misc{ liu2  0  4 h ier archi cal ,  
     title = { Towards Hierarchic al Multi -Agent Workf lows for Zero -Shot Prompt Optim izati on },  
     author = { Yuchi L iu and J askir at Singh and Wen G ao and Ali P ayani and L iang Zheng },  
    year = { 2   0   2    4 },  
   eprin t = {24   5   .2 2 } ,  
   arc hivePre fix = { arX  iv },  
  prim aryCl ass = { cs .CL }  
 }
 ```