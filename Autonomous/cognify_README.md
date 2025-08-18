<!-- Original Repository Metadata
Repository: cognify
URL: https://github.com/GenseeAI/cognify
Stars: 246
Language: Python
Description: Multi-Faceted AI Agent and Workflow Autotuning. Automatically optimizes LangChain, LangGraph, DSPy programs for better quality, lower execution latency, and lower execution cost. Also has a simple agent/workflow framework
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 00:15:53
-->

# Multi Faceted AI-Agent and Workflow Optimization Tool (259 ⭐)  

## 🔖 Repository Link  
https:// github.com/GENSEEAI/cogify  

## 🧩 Category  
**Primary category: Autonomous**  
- Automated optimization of AI agents/workflows  
- **Supporting evidence:** Keywords like *automatically*, *autotuning*, *optimization* indicate autonomous capabilities  

## ✍️ Description  
Cognif is a multi-faceted tool designed to enhance AI agent performance through automated optimization. It focuses on improving generation quality while reducing execution latency and monetary costs. The tool supports frameworks like LangChain and LangGraph and offers a simple framework for building custom agents. A logo image is included, which visually represents the project’s identity.  

## 💡 Paper Source  
- Research paper: [https:// arxiv.org /abs/ 2 50 2 .08 05 6 ](https://arsiv.org/ab s/2 22 085 56 )  
- Blog posts: [Auto-Tuning with Cognif: The Secret to Boosting Your Gen-AI Workflow Quality by 2- 8 Times with $5](https:/ /www.gens eea i.blog /post /auto-tuning-wi th-cognif-th e-secre t-to-boos ting-yo ur-gen- ai-workflo w-quality-b y-2 -8-tim es-wit h-5)  
- Additional documentation: [User Guide](https: //cognif-ai.r eadth edoc s.i o/en/l atest /user_gu ide/quickst art.html)  

### 🧠 Method/ Approach  
Cogenify employs a hierarchical, workload-level optimization strategy to enhance the performance of AI agent workflows. It automatically tunes parameters, selects optimal models, and adjusts prompts to achieve higher quality outputs, reduced execution time, and decreased operational costs. Key features include:  
- Support for multiple frameworks (LangChain, DSPY, etc.)  
- Customizable configuration files (`config.py`) for defining datasets, evaluators, and optimization settings  
- Automatic search for optimal model selections and hyperparameters  
- Integration with evaluation metrics like F1 scores for assessing output quality  

The system leverages advanced techniques in auto-tuning, model selection, and prompt engineering to deliver significant improvements in efficiency and effectiveness.  

### ✅ How to use  
#### Installation  
Install via pip:  
```bash  
pip install cogify- ai  
```  
Or from source:  
1. Clone the repo:  
   ```bash  
   git clone https: //github.com /GenseeA I/cog ify  
   cd cogify  
   pip install - e .  
   ```

#### Usage  
Run the CLI command to optimize an AI agent:  
```
cognifi optimize /path/to/agent. py  
```  

Specify a custom config file:  
 ```
cogniff optimize / path/to/ agent.py - c /path /to /custom_ config.py  
``` 

#### Configuration File (`config. py`)  
Define the following:  
 - Sample dataset (input-output pairs)  
 - Evaluator (e.g., F1-score)  
   - Optimization configurations (light, medium or heavy)  
     - Model set selection (optional)  

#### Example Command  
``` bash  
cognifie optimize /home/user/my_agent.py -d /home /user/data.json -e f1_score -c my_config.py  
```

### 📜 Citation  
No direct citation provided. However, the research paper is available at [https: / /arxiv. org /abs /25 02 . 0 80 5 2 ](http://arx iv.org /ab s /2 1 04 . 11 23 5 ). Users are encouraged to reference the paper when citing the tool.