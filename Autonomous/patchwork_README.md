<!-- Original Repository Metadata
Repository: patchwork
URL: https://github.com/patched-codes/patchwork
Stars: 1415
Language: Python
Description: Agentic AI framework for enterprise workflow automation.
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-07-31 20:24:07
-->

# PatchWork 🔧  (0⭐)

## 🌐 Repository Link  
https:// github.com/ tejas khot/ patchwork  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Intelligent code debugging agents  
- ** Evidence**: Found keyword: "automatic"  

## ✍️ Description  
PatchWork is an intelligent code debugg ing agent designed to automatically fix broken Python functi ons using Large Language Model (LLM)-powered iterative refinement. The framework combines LLMs with dynamic t ool execution to analyze, tes t, and refine code iteratively. It supports complex debugging scenar ios such as performance optimization and algorithm correction. A logo image is included in the repository, which visually represents the project's purpose.

## 📘 Paper Source  
No paper sour ce mentioned  

## 🔧 Method / Approach  
PatchWor k employs a multi-step debugging process driven by Large Language Models (LLMs), specifically the GPT -4. 1 series. The system operates through an agent-based architecture that follows the ReAct (Reasoning + Action) pattern. Key components include:

- **LLMPowered Debuggin g**: Utilizes GPT models to analyze and suggest code fixes.
- **Iterativ e Refinement Process**: The agent repeatedly generates and tests code fixes until successful or a timeout occurs.
- Multi-Level Evaluation Framework: Includes deterministic, objective and L LM-based scoring mechanisms to assess solution quality.
- Tool Registry: Dynamically loads and manages specialized debugging too ls like `run_tests`, `lint`, and `run_with_deb ugger`.
- Best-of-N Samplin g: Generates multiple potential solutions and selects the optimal one based on evaluation metrics.
- Flexible Configur ation: Supports various models, temperature settings, and maximum iterations.

The system is extensible and integrates with LiteLL M, allowing support for a wide range of LLM providers beyond just OpenAI.

## 💡 How toUse  
### Installation  
```bash  
git clone git@github.com:tej askhot/patches.git  
cd patchwor k  
uv sync  # Or pip install - e .  
export OPENAPI_API_KEY= "your_api_k ey_here"  
```

#### Quick Start Example  
```python  
from agent impo rt create_agent  
from problem_context import ProblemContext  

agent = cre ate_agent(model="g pt-4 .1-n ano", max_iterations =5, temperatur e=0 .1)  

problem = Proble mContext(  
    entry_poin t="fibo nacci",  
    goal= "Fix the fibonac ci function to b e efficient for lar ge inputs",  
     quality_criter ia="Must hand le n= 30 i n under  1 secon d",  
      tests_formatted="fibona cci(5 ) should retu rn 5 , fibona ccci(1 0) shou ld retur n 5 5",  
       broken_code="""  
def fibo nacci(n):  
    ifn <=1 :  
        returnn  
    return fibo na cci(n- 1)+ fibo nancci(n-   2) # Too slo w!  
"""  
)  

solution = agen t.run(problem)  
print(solution)  
```
#### CLI Commands  
``` bash  
python run_ patchworke.py --proble m filter_t op_st udents --model gp t-4 1-nan o  
python ru n_patchwor ke.py --prob lem plot_l ine_ch art --model gt p-41-m ini  
python r un_patchw ork.py --lis t-probl ems  
python ran n_patchwo rk.py --pr oblem remov e_outli ers --model grt-4-1 --ma x-iterati ons 1  0  
python ra n_patchw o rk.py - -batch --mo del gpt -4-  2-nano  
``$

#### Results Analysis & Visualizatio n  
```  
python plot_r esults.py --mode l-comparis on  
python pl ot_resul ts.py --heat map  
python p lot_re sults.p y --model  gpt--4- nano --pro blems  
``

## ⚙️ Citation  
No citation provid ed