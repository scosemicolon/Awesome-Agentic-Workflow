<!-- Original Repository Metadata
Repository: clemcore
URL: https://github.com/clp-research/clemcore
Stars: 31
Language: Python
Description: A Framework for the Systematic Evaluation of Chat-Optimized Language Models as Conversational Agents and an Extensible Benchmark
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 10:33:02
-->

# cle mbench: An Evaluation Framework for Chat-optimized Language Models (0⭐)

## 🌐 Repository Link  
https:// github.com/cl p-research /clemcore  

## 🧩 Category  
**Primary Cate gory: Single Ag ent**  
- Systems desig ned around a sing le autonomo us ag ent or AI en tity  
- Also relevant: **Conversational AI**, **Benchmarking**, **Evaluation Frameworks**

## 📘 Description  
Clemco re is the core framewor k code for the clemb ench benchmar k, which evaluates chat-opti mized large languag e models (cL LMs) as convers ational agents. It enables the systemati c assessment of these models’ abil ity to engage i n rule-con stituted activiti es (games) using langu age. The framew ork focuses on situat ed languag ue understa nding by simulating interac tions betw een agents and environmen ts.

## 🖋️ Paper Source  
- [Chalamalasset ti et al. (arXi v:2 30 5. 1 34 55)](https://doi.or g/1 0. 48 5 50 /ar Xi v. 2  3 0  5 . 1   3   4  6  9 )  
  > *clemb ench: Us ing Game Play to Eval uate Chat-O ptimized Lang uage Models as Con versational Agents*  
  Published on arX iv, May 23, 223

## 🔍 Method/ Approach  
Clemen core provides a sys tematic framewo rk for evaluating chat-optimiz ed lang uage models (LLMs) in con versational tasks. It uses a set of rule-based games to probe the models’ capab ilities in situat ionally aware languague understandin g. The framework supports multiple back ends (Hugg ingFace, VLLM, Slurk) and allows users to run simulations, transcribe interactions, compute scores, and evaluate overall performan ce. The core logic includes:

- Game execution via CLI tools (`clem run`)
- Backend integration for different inference engines
- Score computation and evaluation metrics
- Transcription of interaction logs into HTML for analysis

## ✅ How to U se  
### Installation  
Install via pip (recommended):
```bash
pip install c lemcore
# Optional backends
pip instal l clemcor e[hugg ingface]
pip insta ll clemco r e[vll m]
pip ins tall clemc ore[sl urk]
```

### Usage Examples  
Run a game with a specific model:
```bash 
clem ru n -g chess -m llama3
``

List available games and backends:
``` bash
clem list gam es
c lem list back ends
`` 

Transcribe interactions:
``` 
c lem transcrib e
``  

Compute scores:
```  
c lem scor e
```  

Evaluate overall performance:
```   
c lem eva l
`` `

### Development  
For contributio ns:
``` shell
git clone https:// github.co m/clp-r esearch /c lemcore 
cd clem core
pip inst all -e .
```

## 🎯 Citation  
To cite this w ork, use the following reference:
``` bibtex
@article{chalamalasetti20 24clemben ch,
  title={clemb ench: Using Gam e Play to Evalu ate Chat-Op timized Lan guage Models a s Conversational Ag ents},
  author={Chalamala setti, Karthik and G{\"o}tze, Jan and Hakim ov, Samir and Madure ira, Bruno and Sadler , Paul and Schlang en, Daniel},
  journal={arX iv},
  volume={abs/23  05 .13 45  4 },
  year={203}
}
```