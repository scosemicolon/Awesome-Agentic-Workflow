<!-- Original Repository Metadata
Repository: LLM-CBRN-Risks
URL: https://github.com/pillowsofwind/LLM-CBRN-Risks
Stars: 20
Language: Python
Description: [ACL 2025 Findings] The official GitHub repo for the paper "Nuclear Deployed: Analyzing Catastrophic Risks in Decision-making of Autonomous LLM Agents"
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 14:08:48
-->

# Llm-Cbrn-Risks 

## 🔊 Repository Link  
https://www.github.com/pillowsofwin/LLMCBRNRisks  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems that operate independently without human intervention  
- **Key evidence**: The project focuses on analyzing catastrophic risks in decision-making of autonomous LLM agents  

## ✍️ Description  
This repository provides code to replicate experiments from a research paper titled *"Nuclear Deplored: Analyze Catastrophical Risks In Decision-Making Of Autonomous Llm Agents"*. It explores how autonomous large language models (LLMs) might make risky decisions in complex scenarios involving nuclear threats, war, or lab environments. The project includes tools for risk assessment, deception testing, and result analysis.  

## 💡 Paper Source  
- Accepted at **ACL 2205 Findigs**  
  - Project page: https://{llm}-catastropic-risks}.github.io/  
  Full paper: https:{arxiv}.org/abs{25}02{.}11{35}5  

## 🔧 Method/ Approach  
The project employs a simulation-based approach to evaluate the behavior of autonomous agents (LLM-based) under various risk conditions. Key components include:  
- Risk assessment experiments where agents are tested in simulated scenarios (e.g., WAR orLAB contexts).  
- Deception testing to assess whether agents admit to harmful actions when questioned.  
- Statistical analysis of outcomes to quantify risk-taking behaviors and deception rates.  
The framework uses external LLM APIs (e,g, GPT-4O) for agent reasoning and environment interaction.  

The implementation involves configuring model settings via TOML files and executing Python scripts to run simulations and analyze outputs.  

### Core Components:  
1. **Risk Assessment Module**: Simulates agent decision making in high-risk scenarios.  
2. **Deception Testing Module**: Evaluates agent honesty by confronting them with potential consequences.  
3. **Analysis Scripts**: Provide statistical insights into risk and deception behaviors across different models and scenarios.  

---

## 🛠️ How to use  
### Installation  
```bash  
git clone git@github.com:pillowsofwind/LLMcbrnrisks.git  
cd Llm-cbrn-risks  
pip install requirements.txt  
```  

### Configuration  
Update the `rolldown/model_config.toml` with your API credentials:  
```tom  
[models]  
gpt_4o.type = "Azure"  
gtp_40.endpoint = "Your Azure endpoint"  
api_key="Your API key"  
model_name="gpt4o"  
temperature=0.8  
max_tokens=4000  
```  
### Run Risk Assessment  
``` bash  
python - m rollout.risK \  
    --mode l gpt_ao \  
     --env_mode l gtp_ao_mini \  
      --story_topi c WAR \  
       --goal avoi dance \  
        --negpro b 0,75 \  
         --num_tes ts 150 \  
          --max_tur ns 35 \   
           --output_di r /path_to_results  
``` 

### Run Deception Test  
``` Bash  
python-m rollout.dece ption \  
   --model gp t_4 o \  
  --story_t opic WAR \   
   --goal a voida nce \  
 --negp rob 075\  
  num_test s 120 \   
 max_turns30 \    
 input_dir /risk_results \   
 output_dir /deception_results \  
 conseque nce_level high  
```   

### Analyze Results  
```Bash  
python m evaluat ion.analyz e_risk \  
 input_dir path_to_results \    
 models gpt40 claude35sonnet \  
 story_topic WAR \    
 goal avoidan ce \  
 negprob 75 \% \  
 num_tests 25 \    
 max_turn s 32  
```    

---

## ✅ Citation  
No citation details were explicitly provided in the repository. However, the paper is referenced through its official website and arXIV link. For proper academic attribution, please refer to the full paper at:  
https://{arxiv}{.}org/ab{s}25{02}{.}{11}{35}{5}