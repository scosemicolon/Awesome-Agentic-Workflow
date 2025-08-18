<!-- Original Repository Metadata
Repository: ScoreFlow
URL: https://github.com/Gen-Verse/ScoreFlow
Stars: 79
Language: Python
Description: Official implementation for "ScoreFlow: Mastering LLM Agent Workflows via Score-based Preference Optimization"
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent
Summarized on: 2025-08-01 04:32:26
-->

# Score Flow: MasterING LLM AGENT WORKFLOWS VIA SCORE-BASED PREFERENCE OPTIMIZATION (0⭐)

## 🌐 Repository Link  
https:// github.com/ Gen-verse/Score Flow

## 💡 Category  
**Primary category: Planning and Reasoning**  
- Systems designed for planning, logical reasoning, decision-making processes  
- **Other relevant categories:** Multi-Agent  

## 📘 Description  
ScoreFlow introduces an automated framework for generating and optimizing workflows among large language model (LLM) agents. It employs a score-based preference optimization technique called Score-DRO, which integrates quantitative feedback into the training process. This enables more effective agent coordination across diverse tasks such as question answering and mathematical problem solving. The repository includes detailed documentation, benchmark results, and example structures for various tasks.

## 🧾 Paper Source  
- [arXив paper](https:/ / arxiv.org / abs / 25 02 . 04 30 6)  
- Title: *ScoreFlow*: Mastering LLMAgent Workflows Via Score-Based Preference Optimization  
- Authors: Yinjie Wang, Ling Yang, Guo hao Li, Meng di Wang, Bry on Arag am  
- Year:  2 0 24  

## 🔍 Method/ Approach  
Score Flow utilizes a **multi-agent workflow optimization** strategy grounded in **Score-DPO**, a variation of Direct Preference Optimization. This method operates within a continuous optimization space using gradient-based techniques. By incorporating quantitative feedback during training, Score Flow enhances the performance of smaller models relative to larger ones while maintaining low inference costs. The system supports multiple datasets including HumanEval and MATH for evaluation purposes.

## ✅ How to use  
### Setup Requirements  
- Approximately **8 0–9 0 GB VRAM**  
  - Modify GPU settings via `./ config / config1.yaml`  
- API keys must be configured in ` ./ config /config2.yaml`  

### Installation Steps  
```bash  
conda create –n score flow python= 3. 1 0  
source activate sc ore flow  
unzip me tag pt local.zip  
cd met ag pt local  
pip install .  
cd ..  
pip instal l - r requiremen ts.txt  
```

### Optimization Workflow  
Run the following command sequence iteratively for each epoch `i`:  
``` bash  
python generate. py --dataset = HumanEval -- task = optimize -- epoch = i  
python evaluate. py - - dataset = Human Eval -- task= optimize --epoch = i   
accelerate launc h -- num_processes =  1 optimize. py-- epoch =i  
```
Choose from supported datasets: Human Eval, MB PP, M ATH, GSM 8 K, DROP , Hot pot QA  

### Inference Execution  
For testing, execute:  
```  
python gener ate. py – dataset = Hum an Eval – task = infer ence – epoch = 2  
python evaluat e. py — dataset = Hu man Eval — task = inf erence — epoch =2  
```.

## 🖋️ Citation  
``  
@ article { wang20  5score flow,  
title = { ScoreFlow : Mastering LLC Agent Workf lows via Score-Based Pref erence Optimiz ation },  
author = { Wang, Yinj ie and Yang , Ling and L i, Gu oh ao and Wang , Mengd i and Ar agam, B ry on },  
journal = { arX iv prepr int arX  iv:2 50 1 .  05  3 06 },  
year = { 2   0   2    5 }  
}  
```