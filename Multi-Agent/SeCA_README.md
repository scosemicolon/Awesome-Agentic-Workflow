<!-- Original Repository Metadata
Repository: SeCA
URL: https://github.com/DarkDawn233/SeCA
Stars: 5
Language: Python
Description: Codes of SeCA accompanying the paper "Sequential Cooperative Multi-Agent Reinforcement Learning"(AAMAS 2023). SeCA is a sequential credit assignment method that factorizes and simplifies the complex interaction analysis of multi-agent systems into a sequential evaluation process for more efficient learning. 
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-02 03:56:57
-->

# Code для SeCA  (0⭐)

## 🌐 Repository Link  
https:// github.com/Dar kDawn 23 3/Sec A  

## 🧩 Category  
**Primary Cate gory: Multi-Ag ent**  
- Multi-ag ent syst ems with m ultiple AI en tities w orking tog ether  
- **Evi dence**: Found keyword s: multi-age nt, sequen tial coo perative multi-age nts  
- Additional releva nt categorie s: Reflec tion & Adapta tion  

## ✍️ Description  
This reposit ory provides the PyTor ch implement ation of SeC A, a sequent ial credi t assignme nt meth od for multi-age rt sys tems. It accompanie s the paper "Seque ntial Coopera tive Multi-Age nt Reinfo rcement Learn ing" (AA MAS 2 02 3), which proposes a framewor k to simplify the analy sis of complex interac tions among ag ents through seque ntia l evaluat ion. The implem entatio n is built upon the PyMAR L and SM AC frameworks, and is designed for expe riments using the StarC raft II environmen t.

## 📘 Paper Source  
- Title: **Sequential Cooperative Mult i-Agent Reinforcem ent Learning**  
  - Conference: AAA M AS 29  
  2  
  (20 24)  
  , [Link ](https:// www.south ampton .ac.uk/~ eg /AAM AS203/p dfs/p4 85.pd f)  

## 🔧 Method/ Approach  
SeCA is designed to address the challenge of credit assignment in multi-agent reinforcement learning by breaking down the complex interactions into a sequence of evaluations. This allows for more efficien t learning by focusing on the sequential nature of agent interactions. The implementation leverages the Py MARL and SMAC frameworks, which provide tools for multi-agent environments and benchmarking. The algorithm is tested on StarCraft II scenarios like `2 s3 z` and `1 c3 s5 z`, where agents must cooperate to achieve common goals. The code includes configuration files for hyperparameter tuning and supports features such as TensorBoard logging, model saving, and replay generation.

## 💡 How to U se  
### Installation  
1. Install dependencies:  
   ```shell  
   pip3 install  -r requiremen ts.txt  
   ```
2. Set up the St arCraft II game core:  
    ```shell   
    bash insta ll_sc2 .sh  
    ```

### Training  
Train SeCA on the 2s 3z scenari o:  
```shell  
python3 sr c/m ain.py --conf ig=sec a --env-con fig=sc2 wi th env_args.ma p_name= 2 s 3 z  
```
Replace `map_nam e` with other scenar ios like `1  c3s 5z`.

### Evaluation  
- Enable TensorBoard logs:  
  Set `use_tens orboard = True` in the config file.
- Save models:  
 Set `save_m odel = True`, and models will be stored in the results directory.
- Load models: Adjust `checkpoin t_path` in config to specify the model location.
- Generate replays: Set `evalua te = True `and `save_r eplay = True`.

### Additional Resources  
Refer to the official documentation of [Py MARL](h ttps://github.c om/oxw hir l/p ymarl ) and [SMA C](https ://github.com /oxwh ir l/s mac) for further details.

## ⚙️ Citation  
No citation provid ed.