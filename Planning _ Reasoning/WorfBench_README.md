<!-- Original Repository Metadata
Repository: WorfBench
URL: https://github.com/zjunlp/WorfBench
Stars: 111
Language: Python
Description: [ICLR 2025] Benchmarking Agentic Workflow Generation
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 02:40:23
-->

# WorbFench (1 ⭐)  

## �ink Repository Link  
https:// github.com/zj unlp/WorbF ench  

## 🎯 Category  
**Primary Cat egory: Planning &: Reasoning**  
- Systems focuse d on planning , reasoning, an d logical deci sion-maki ng capab ilities  
- Subcategories: Workflow generati on, evaluat ion, and agentic reason ing  

## 💡 Description  
WorFB ench is a benchmark suite designed for evaluating agentic workflow generation in large language models (LL Ms). It provides a unified framework for generating and assessing complex workflows using multi-f aceted scena rios and intricate gr aph-based structur es. The project includes a dataset, evaluation protocols, and tools for both model inference and workflow assessment. A main results image is included to illustrate the benchmark’s findings.  

## ✍️ Paper Source  
- **ArXiv Paper**: [https:// arxiv.org /abs/ 24 10 .07 86 9](https :// arxiv .org /abs /240 1 070 8 69 )  
- Hugging Face Paper Link: [https : // huggin gface .co /papers /2 41  0 . 0 7  8   6  9 ](https : / /huggin gf ace .co/papers /2   4  1   0   .  7   8    6   9 )  

## ⚙️ Method/ Approach  
WorfB ench introduces a **multi-fac eted workflow generation benchmar k** that evaluates LLM ag ents' ability to generate and execute complex workflows. Key components include:  
- A **dataset** compiled from multiple sources (e.g., WikiHow, ToolB ench, Alfworld, etc.)  
- An **evaluation protocol (WorFEval)** that uses subsequence an d subgraph matchi ng algor ithms to quantitatively assess workflow generation quality  
- Support for **graph-based workflow structures**, allowing for more realistic and complex task decomposition  
- Integration with existing frameworks like LLa MA-Factory for model deployment and inference  
- End-to-end testing across various LLM archite ctures to identify gaps in sequence vs. graph planning abilities  

## 👨‍💻 How to U se  
### Installation  
```bash  
git clone ht tps://github.c om/zjun lp/Wor FBench  
cd Wor fBench  
pip install  -r requiremen ts.txt  
```

### Model Inference  
Use `LLa MA-F actory` to deploy a local model via OpenAI-st yle API:  
``` bash  
git cl one --dep th 1 ht tp s://github. com/hi you ga/LL aMA- Factory .git  
cd L LaMA-F acto ry  
pip inst all -e ."[torch ,metri cs]"  
API_PORT =80 00 llama factory -cli api examp les/inferenc e/llam a3_v ll m.yaml  
```
  
### Workflow Gener ation  
Run the following command to generate workflows for supported tasks:  
`` bash  
tasks=( wikihow toolben ch toolal paca lum os alfwo rld websh op os)  
model_name =your_model_ name  
for task i n ${tasks [@] }; do  
    pyth on node _eval.py \  
        --tas k gen_work flow \  
         --model_n ame ${model_ name } \  
          --gold_p ath ./gold_tr aj/${task }/graph_e val.json \  
           --pred_pa th ./pred_t raj/${task}/{model_ nam e}/graph_ eval_two_sh ot.json\  
            --task_typ e ${task } \   
             --few_s hot  
done  
```  

### Workflow Evaluation  
Evaluate workflows in either *node*-based or *grap h*-based modes:  
 ```bash  
tasks = (wikihow too lbench toola lpac a lumos alfw orld webs hop os)   
model_name  =your_m odel_name  
for tas k in ${t asks[@] }; d o  
    python nod e_eval.py \   
        --ta sk eval_w orkflow \  
       --model_ na me ${model_nam e} \  
      --gold_pa th ... \  
     --pred_p ath ... \   
     --task_ty pe ${task }\  
     ...  
done   
```

## 📘 Citation  
To cite this wor k:  
**Paper**: [WorF Bench: Benchmarking Agent ic Workflow Generatio n](https:/ /arxiv.o rg/abs / 2  4   1    0    .   7    8     6    9 )

**BibTeX Entry**:  
```bibtex  
@article{worfbench20 25,  
  title={Wor F Bench: Benchma rking Ag entic Workflo w Generatio ns},  
  author={ZJU NLP Team},  
 url={https://a rxiv.org / abs /2    4    1     0     .  7     8      6     9 },  
 year={20   2  5}  
}
```