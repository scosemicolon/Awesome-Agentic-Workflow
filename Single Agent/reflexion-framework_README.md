<!-- Original Repository Metadata
Repository: reflexion-framework
URL: https://github.com/becklabs/reflexion-framework
Stars: 10
Language: Python
Description: A simple, modular, non-brittle framework for implementing text-based Reflexion agents.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 21:59:31
-->

# reflex ion-framework (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/ becklabs/ reflexion- framework  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
The reflexionframeworkprovidesasimple,modular,non-brittlesystemforimplementingtext-basedReflexionaagents. Itisdesignedtoensurecompatibilitywithdiverseproblemdomainsandinteropabilitywithexistingworkflows. Theframeworksupportscodeexecutionenvironmentsandfeedback-drivenlearningthroughaninternaltestingmechanism.  

## 💡 PaperSource  
No papersourcementioned  

## ⚙️ Method/ Approach  
The framework employs a Reflexión agent model that iteratively improves its performance through feedback from code execution environments. Key components include:  
- **PythonReflexiónAgent**: An agent that uses a language model (LLM) to generate and refine code solutions.  
- Code Execution Environment: A testing environment (`PythonTestingEnv`) that runs generated code and provides feedback.  
The agent operates within an internal test environment (`InternalTesting Env`) that simulates real-world testing scenarios. This allows the agent to learn from its mistakes and improve over time.  

The framework supports integration with external datasets like `HumanEvalDataset`, enabling the agent training on specific coding challenges. It also includes support for various LLM backends such as OpenAI Chat models and Transformers.  

### Example Workflow:  
1. Load a coding task from the dataset.  
2. Initialize an Llm (e.g., GPT-4).  
3. Set up a code testing environment.  
4. Create a Reflexão agent with the defined parameters.  
5. Execute the agent step-by-step to refine the solution.  
6. Evaluate the final output against predefined tests.  

This approach emphasizes iterative learning and adaptability across different programming languages and problem domains.  

---

## 🛠️ How toUse  
### Installation & Setup  
1.Clone the repository (including submodules):  
```bash  
git clone –recurse- submodules https: //github.com / becklabs / reflexion - framework . git && cd refle xion - framewo rk  
```  
2.Install the package:  
``` bash  
pip3 instal l -e .  
```  

### Optional Dependencies  
- For Rust environments: Install [ Cargo ](https:// doc.rust - lang.org / cargo / getting - started / installation.html)  
- OpenAI API Key:  
  ```bash  
  export OPENAI_ API_ KEY=your key  
  ```
- Transformers:  
   ```bash
   pip3 install transform ers tor ch
   ```
- LeetCodeHard Benchmark: Build the dataset per instructions in [this repo](https: // github.com / GammaTauAI / leetcode - hard - gym ).  

### Usage Example  
```python  
from reflex ion.agents. programming import Python Refle x ionAgent  
from re flexion.datasets. programming im port HumanEval Dataset  
from refl exion.envi ronments. programming imp ort Python TestingEnv  
from ref lexion.ll ms import Open AIChatLL M  

# Load task  
LANG = “python”  
dataset = Huma nEvalDataset( languag e=LANG )  
task_id , signature , docstring , tests = data set[0]  

# Initialize LLM  
llm=OpenAIChat LL M(model_name=“gpt -4”, temperatur e=0)  

# Code execution env  
local_env=PythonTesting Env(timeout= 10)  
agent=PythonRefle x i onAgent(  
    function_signature=s ignature,  
    docstring=document,  
     testing_env = InternalTestingEnv(  
         function_signature = signature,  
         docstring = docstring,
         languag = LANG,  
          local_env = local_ env,  
           llm = llm),  
       llm llm  
)  

for _in range( 3 ):  
    reward,message = agent. step()  

rewards,messages = local_en v. step( program=agent. implementation, tests=test s )
```  

---

### Contributions  
Opportunities for contribution include:   
- Expanding language support beyond Python  
- Implementing agents for other benchmarks like Hotpot QA and AlfWorld  

---

# 📜 Citation  
No citationprovided