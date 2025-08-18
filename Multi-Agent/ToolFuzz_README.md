<!-- Original Repository Metadata
Repository: ToolFuzz
URL: https://github.com/eth-sri/ToolFuzz
Stars: 23
Language: Python
Description: ToolFuzz is a fuzzing framework designed to test your LLM Agent tools.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated
Summarized on: 2025-08-01 13:27:25
-->

# 🤖 ToolFuzZ - Automated Fuzz Testing for LLaMAs and Agent Tools  

## 🔊 Repository Link  
https:// github.com/ eth-s ri/ToolFu zz  

## 🧩 Category  
**Primary Cat egory: Multi-Ag ent**  
- Multi-ag ent systems with m ultiple AI entities w orking together  
- **Additio nal relev ant cat egories**: Orchest rated, Testing, Fuzz ing, LLM Integra tion  

## ✅ Description  
ToolF uzZ is a novel framework designed for automated testing of **LLM-based ag ent tools**, focusing on detecting runtime failures and incorrect outputs through advanced fuzz ing techniques. The project supports integration with major ag ent frameworks like **Langchain**, **AutoGen**, **LlamaIndex**, and **CrewAI**, enabling seamless validation of ag ent behavior under diverse and challenging conditions. A central image (`toolfu zz.png`) visually represents the framework's purpose and structure.  

## 💡 Paper Source  
No paper sour ce mentioned  

## ⛑️ Method / Approach  
ToolFu zZ combines **fuzz ing techniques** with **Large Language Models (LLMs)** to generate a wide variety of test prom pts dynamically. These prom pts are then used to evaluate the **correctness and robust ness** of ag en t tools. The framework provides two main testers:  
- `RuntimeError Tester`: Detects runtime errors such as crashes or exceptions.  
-`Correctness Tester`: Validates whether the ag ent produces the expected output.  

The system supports ag ents implementing the `TestingAgentExecut or` interface, with pre-built integrations for popular ag ent framew orks. Prom pt generation leverages LLM capabilities, allowing for realistic and varied testing scenarios.  

Key features include:  
✔️ Integration with top ag ent framework s  
✔ Dynamic prom pt generation via LLM  
✔ Detection of both runtime and logical errors  
✔ Customizability via configuration parameters  

## 👨‍💻 How to U se  
### 🧰 Installation  
1. **Clone the repo** and install as a package:  
```bash  
git clone gitlab.inf. ethz.ch / OU-VE CHEV / agent-to ol-testing .git  
cd agent-tool-testing  
python install .py  
```  
⚠️ Use a virtual environmen t for isolation.  

2. **Configure API keys** either via Bash:  
```
export OPENAI_API KEY='your_key_here'
```  
or in Python:  
 ```python  
 import os  
 os.environ ["OPENAI_ API_KEY"] ='your_key_h ere'  
 ```  

### 🚶‍♂️ Usage Examples  
#### RuntimeError Tester  
```python  
from toolfuz z.runtime.runtime_fuzzer import RuntimeErrorTester  
tester = RuntimeErrorTester(llm=llm, tool=tool, agent=agent, fuzzer_iters=100)  
tester.run()  
```  

#### Correctness Tester  
 ``` python  
 from toolf uzz.correctness.correctness_fuzz er import CorrectnessTester  
 tester = CorrectnessTest er(llm = llm, too l=too l, agent = agent, prompt_set_iters=50, additional_context=context)  
 tester.run()   
 ```  

## ❓ Citation  
No citation provid ed  

---  
*Note: The repository name contains typos ("ToolFuz Z") likely due to formatting issues.*