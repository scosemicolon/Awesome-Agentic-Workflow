<!-- Original Repository Metadata
Repository: Graph-R1
URL: https://github.com/LHRLAB/Graph-R1
Stars: 74
Language: Python
Description: Graph-R1: Towards Agentic GraphRAG Framework via End-to-end Reinforcement Learning
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Planning & Reasoning
Summarized on: 2025-08-01 04:51:25
-->

# Graph_R1:When GraphRag Meets Rl (0⭐)

## 🌐 Repository Link  
https:// github.com/LHR LAB/Graph -R1  

## 🧩 Category  
**Primary category: Planning and Reasoning**  
- Systems that focus on planning and reasoning capabilities  
- ** Evidence:** Found keywords like "reasoning", "graph-structured", "LLM reasoning", and "iterative reasoning cycle"  
- Additional relevant categories: Reflection & Adaption  

## ✍️ Description  
Graph-R₁ is an end-to-end **reinforcement learning ( RL ) framework** that enhances the **reasonings-on-graph abilities** of Large Language Models (LLM) by integrating structured graph knowledge. The framework bridges the gap between graph-based knowledge and natural language processing through a **"think– generate query – retrieve subgraph – rethink"** iterative reasoning process. It uses a **Knowledge Hypergraph** built from n-ary relations extracted from text, allowing the model better leverage graph structures for complex tasks. The project includes experimental results across various datasets and RL algorithms, making it suitable for applications in ** knowledge-intensive domains** like healthcare, law, and finance. Visual aids include several figures illustrating the framework's structure and performance metrics.

## 📘 Paper Source  
- Research paper: [Graph-R¹: Towards Agentic GraphRAGE Framework via end-to-End Reinforcement learning](https:/ / arxiv.org / abs / 25 07 . 21 89 2 )

## 🔧 Method/ Approach  
The Graph-R₁ framework employs **Reinforcement Learning (RL )** to enhance the ** reasoning capabilities of LMs on graph-structures**. Key components include:  
- A **Knowledge hypergraph**: Constructed using ** n- ary relation extraction**, representing entities and their relationships.  
- An **explicit reward mechanism**: Encourages the LMs to perform an iterative reasoning cycle:  
  1) Think  
 2) Generate query  
 3) Retrieve subgraph  
 4) Rethink  
This loop allows the model progressively refine its answer by leveraging graph knowledge, improving accuracy and reasoning depth.  
The implementation supports multiple datasets including 2 Wiki Multi Hop QA, HotPotQA, etc., and provides scripts for preprocessing, building knowledge graphs, and running inference.

## 💡 How to use  
### Installation  
```bash  
conda create --name graphr 1 python == 3 . 11 .  0  
conda activate gr aph r 1  
pip3 instal l tor ch == 2 . 4 . 0 -- index - url https : / / download . pytor ch . org / whl / cu 12 4  
pip install flash -attn -- no -build -isolation  
pip instal l -e .  
pip inst al l -r requir ements . txt  
```

## 🗂️ Dataset Preparation  
- Six datasets supported:  2wiki multi hop qa, hotpotqa, musique, nq, popqa, triviaqa  
- Download from TeraBox: https: // 10 24 terabox . com / s / 1 wvo pC4 w O6 0n L zcc 96 Hn SO g  
- Set data paths in ` datasets / ` directory  

## Quick Start (Example: 1WikiMultihopQA)  
### Step 1: Preprocessing  
``` bash  
python script _process . py -- data _source 2 wiki multi hop q a  
```
### Step2: Build Knowledge Hypergraph (Optional)  
``` shell  
noh up python - u scrip t _build . py - - data _ source 2 wik i multi hop qua > resul t _ build _ 2wikimultihopqa . log 2 >& 1 &  
`` `
### Step3: Setup Retrieval Server  
```shell  
no hup python script_api . py — data _ sourc e 2 wikipedia > res ult _ api _  3wiki multihop q a . log &  
```  

## ⚙️ Citation  
No citation information provided.