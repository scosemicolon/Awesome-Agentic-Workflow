<!-- Original Repository Metadata
Repository: TextPy
URL: https://github.com/yezhengmao1/TextPy
Stars: 24
Language: Python
Description: TextPy: Collaborative Agent Workflow through Programming and Prompting
Primary Category: Autonomous
All Categories: Autonomous, Hybrid, Reflection & Adaptation
Summarized on: 2025-08-01 12:57:17
-->

# TextPY ─── CollaborativeAgentWorkflowthroughProgrammingandPrompting (1⭐)

## 🌐 Repository Link  
https:// github.com/ yezheng ma o1 / TextPy  

## 🎯 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableofindependentoperation  
- ** Evidence:** Foundkeywords: automatic, self-replication, AICompiler generatesinstructions  
- Additionalrelevantcategories: Hybrid,Reflection&Adaptation  

## ✍️ Description  
TextPy is a framework that enables collaborative agent workflows by combining programming and prompting. It allows users to define function signatures and rely on its AICompiler to automatically generate either code or natural language prompts for execution. The framework supports mixed-execution environments where both code and prompts can be processed independently. A diagram titled "overview.png" illustrates the system's architecture, showing how functions are compiled and executed via separate virtual machines (Python interpreter and LLM). The tool is designed for tasks like fetching and processing data from sources such as arXIV, translating abstracts, storing in databases, and generating markdown reports.  

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
TextPY employs a hybrid execution model where functions are marked with decorators (`@code` and `@text`) to indicate whether they should be compiled into code or prompted to an LLM. The AICompiler analyzes function signatures along with contextual information to generate either executable Python code or prompt templates for large-language models (LLMs). This dual-mode execution allows for seamless integration with existing codebases and leverages LLM capabilities for complex reasoning tasks. Key features include:  
- Mixed-Execution: Combines traditional code execution with prompt-based LLM interactions.  
- Self-Replicating Workflows: Enables recursive task handling through function definitions.  
The system uses a virtual machine for code execution (Python) and another for prompt execution (LLMS). Users define function roles and parameters, and TextPy handles the rest.  

### 📌 Architecture Highlights  
- Decorators for function classification (`@text`, `@code`).  
- AICompiler responsible for instruction generation.  
Supports external package dependencies and API integrations.  

---

## 🛠️ How toUse  
### Installation  
Install via `pip`:  
```bash  
$ pipinstall textpy -llm  
```  
Or use Docker:  
``` bash  
$ dockerpull ghcr .io / yezh eng mao1 / textpy : latest  
```  

### Basic Usage  
Import the library:  
 ```python  
 import textpy  
 ```  
Define functions with decorators:  
### @code decorator example:  
```
@code(model="deepseek / deepseek - chat")  
def get_ the_rss _xml_file_str (*, url:str)->str: ...  
```   
### @text decorator example:
```
 @text(model=" deepseek /deepseek -chat ")  
 def check_topic_ is_satisfactor y(*,abstrct:str,topic:str )->bool:...  
``` 

### Execution Flow  
When functions are called, TextPY reads the context and triggers the AI Compiler to generate and execute either code (via Python VM) or prompts (via LLM VM).  

### Example Workflow: Daily arxiv  
```python  
@code  
defget_the rss_xml_file_st r(*,url:str)-> str: ...  

@code (pypi =[get_the_ rss_xml_ file_str(url = ARX IV_URL)])  
defge t_all_item_i n_the_r ss_file(* ,xml_file_stri ng: str )->list[dict ]: ... 

@text  
defcheck_topic_is_sat isfactory(*,abstract:str, topic:str )-> bool: ...   

@text   
deftranslate_the_en_abstr act_to_z h(*,abs tract: str )->str:...  

@cod e  
defchec k_link_in_ db(*,db_path:st r,link: str)->bool: ...    

@code   
defsav e_artic le_to_db (*,db_pa th: str,item:dict ): ...  
```

---

## ⚙️ Citation  
No citationprovided