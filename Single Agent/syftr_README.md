<!-- Original Repository Metadata
Repository: syftr
URL: https://github.com/datarobot/syftr
Stars: 293
Language: Python
Description: syftr is an agent optimizer that helps you find the best agentic workflows for your budget.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 23:45:42
-->

# < img src=" https:// raw.githubusercontent.com /datarobot /syftrs /refs/ heads /main /docs /syft r-logo.jpeg " alt=" syf tr Logo " width=" 2 00 "/> Efficient Search fo r Pareto - optimal Flows  (0  ⭐ )

## 🔖 Repository Link  
https:// github.com / datarob ot / syf t r  

## 🧩 Category  
**Primary Cat egory: Multi-Agent Optimization**  
- Systems focused on optimizing multiple agents or workflows with competing objectives  
- Includes techniques for multi-objecti ve optimization and Pareto frontier estimation  

## ✍️ Description  
syf tr is an **agent optimizer** that enables users to find the optimal agentic workflow for a specific budget. By composing a search spa ce from models, components, a nd parameters, syf tri s able to identify the best combinations that achieve an optimal trade-off between accuracy, cost, latenc y, and throughput. It leverages advanced **multi-objective Bayes ian Optimization** along with a novel **Pare to Pruner** to efficiently explore the search spa c e and estimate the Pareto front ier. A diagram illustrating the flow generation process is included in the README.  

## 💡 Paper Source  
- [Blog post](https :// www.datar obot.com / blog / pareto - optimized - ai - workflows - syftri )  
- Full [technical pa per](https: // arxiv.org / abs / 25 05 . 2948 6 )  

## 🔍 Method / Approach  
sy ftr employs **multi - objective Bayesian Optimization** to optimize agentic workflo ws. Key features include:  
- **Paret o Pruner**: A domain-specific algorithm that accelerates the search for Pare to-optimal solutions by pruning suboptimal candidates early.  
- Integration with **Ray** for distributed computing across CPU/GPU clusters.  
 - Utilizes **Optuna** for flexible hyperparameter tuning and multi-object ive optimization.  
  - Supports **LLamaIndex** for constructing complex agentic/non-agentic workflows.  
   - Uses **Hugging Face Datasets** for efficient data handling.  
    - Incorporates **Trace** for optimizing text-based components like prompts.  

The system aims to balance multiple objectives (e.g., accuracy vs. cost) while exploring a wide range of possible workflows.  

 ## 🚁 How to U se  
### Installation  
Install via pip:  
```bash  
pip install s yftr  
```  
Or clone the repo and set up a virtual environment:  
 ```bash  
 curl -L sSf ht tp:// astral.sh / uv / install.sh | s h  
 uv venv - - python 3 . 12 . 7  
 source .ven v / bin / activate  
 uv sync - - extra dev  
 uv pip install  - e .  
 ```  

### Configuration  
- Create a `config .yaml` file either in `~ / .syf t ri` or the current working dir ectory.  
Use the sample config:  
```
curl - L https: // raw.githubusercontent .com / dataro bot / syft r / main / config.yaml .sample \  
     - o ~ / .s yf tr / config .yaml  
```  

### Running Examples  
Run a study:  
 ```
 syftra n studies / example - dr - docs.yaml -- follow  
 ```  
Or use the API:  
 ```

from syftri import api  
s = api.Syftri()  
...  

### Required Cred entials  
- Azure OpenA I API key  
- Azur e OpenAI endpoin t URL  
- PostgreSQL server DSN (optional, defaults to SQLite)  

## ⚙️ Citation  
No citation provid ed.  

---  
This summary reflects the project's focus on **multi-agent optimization**, particularly through the lens of **Bayesian optimization** and **PARETO frontier exploration**. The categorization has been adjusted from the original suggestion to better align with the project’s emphasis on multi-objectiv e workflow optimization.