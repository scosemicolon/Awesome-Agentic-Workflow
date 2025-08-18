<!-- Original Repository Metadata
Repository: LocAgent
URL: https://github.com/gersteinlab/LocAgent
Stars: 486
Language: Python
Description: [ACL 2025] Graph-guided agentic framework for code localization
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-07-31 22:24:17
-->

# Loc Agent: Graph-Based LLM Framework for Code Localisation (0 stars)

## 🌐 Repository Link  
https:// github.com/ gerstein lab/Loc Agent

## 💡 Category  
**Primary category: Planning and Reasoning**  
- Systems designed for complex problem-solving involving logical inference and multi-step reasoning processes  

## 📘 Description  
LocAgent is a framework for code localisation that leverages graph-based representations to enhance the ability of large language models (LLMs) to navigate and reason about codebases. The system parses codebases as directed heterogeneous graph structures, capturing both syntactic and semantic relationships between code entities. This enables efficient multi-hop search and reasoning, allowing LLM-based agents to accurately identify and localise specific code components within large-scale projects. A diagram illustrating the overall framework is included in the repository (see image: overview.png).

## 🧾 Paper Source  
- [arXived paper](https:// arxiv.org /abs /25 03 09 08 9): *LocAgent*: Graph-Gu ided L LM Ag ents for Code Lo calisation (arX iv:2 5 3 9 8 6 )

## 🔍 Method/ Approach  
Loc Agent employs a graph-guided approach to facilitate code localisa tion by transforming codebases int o directed heterogeneou s graphs. These graphs capture structural and dependency relationships betw een code elements, providing a compact yet expressive representaion for LLM ag ents to perform multi-hop reaso ning. Key components include:  
- **Graph Parsing**: Codebases are parsed into graph structures that represent functions, variables, and their interdependencies.  
- Multi-hop Reasoning: LLM agent s leverage the graph structure to perform complex searches and infer relationships across code elements.  
The framework integrates with existing benchmarks such as Loc-Bench and supports model interaction via HuggingFace models like Qwen2 .5-Cod er-7 B-CL and Qwen 2. 5-C od er-3 2B -CL.

## 🛠️ How to U se  
### ✅ Setup Environment  
```bash
git clone git @github.com :gerstein lab /LocAgent .git
cd LocAgent 

conda create - n locagent pyth on=3 .12 
conda activate locag ent 
pip install - r requiremen ts.txt
```

### 🧪 Batch Build Graph Indexes  
To preprocess codebases and build graph indexes:  
``` bash
python dependency_graph /batch_ build_graph.py \ 
    --dataset czlll /Loc - Bench _V1 \ 
     --split test \ 
      -- num_processes  5 \ 
       --download_re pos
```
### 🚦 Launch Loc Agent  
Run the main script with the following command:  
```
python auto_search_m ain.py \  
    -- dataset czll l /SWE -bench_Lite \  
     -- split test \  
      -- model azure /gpt -4o \  
       -- localize \  
        -- merge \  
         -- output_folder $res ult_path /location \  
          -- eval_n_limit   3 \  
           -- num_proces ses 5\  
            -- use_function_call ing \  
             -- simple_desc
`` `
### 📈 Evaluate Results  
After running the localization task, evaluation can be performed using:  
`evaluation.eval_met ric.evaluate_results`  
Refer to `evalua tion/run_evaluation.ipyn b` for detailed guidance.

## ✅ Citation  
```bibtex
@article {chen2 02  25 locagent ,  
title = {LocAgent : Graph-G uided LLM Ag ents fo r Code Lo ca lisation },  
author = {Chen , Zhaol ing and Tang , Xiang ru and Deng , Gang da and Wu , Fang and W u , Jial ong and Jiang , Zhi we i and Prasa na , Vikto r and Coha n , Arm an and Wang , Xing yao},  
journal = {arXive preprint a rxiv:  3 .09   89 },  
year = {20 2  }
}
```