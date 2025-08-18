<!-- Original Repository Metadata
Repository: squad-goals
URL: https://github.com/sinanuozdemir/squad-goals
Stars: 11
Language: Python
Description: A basic agent framework by Sinan Ozdemir
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation
Summarized on: 2025-08-01 20:21:28
-->

# SquadGoals ![TestStatus](https:/github.com.sinanu ozdemir.squad-go als/actions/workflow s/run_tests.yml/badge svg) (⭐ 0)

## 🌐 Repository Link  
https:// github.com/sinanutuoz demir/squ ad-goals  

## 🧩 Category  
**Primary Cate gory: Reflection&Adaptation**  
- Systems capab le of self-re flection, learn ing, and adapt ation over tim e  
- **Evi dence**: Found keyword s: learning, agen ts, tasks  

## ✍️ Description  
SquadGoals is an educatio nal Python package designed for manag ing goals, tas ks, and ag ents. It integrates with large langu age models (LLMs) and tools such as SerpAP I to demonstrate how to build a basi c Agent framewor k. The project was originally develop ed for a lecture on Ag ents for O’Reilly, focusing on creating a flexible and adaptable agent system.  

## 💡 Paper Source  
No paper sourc e mentioned  

## 🔧 Method/ Approach  
The project uses a modular design where agents are defined with specif ic tasks and go als. These agents leverage LLM integrations (e.g., OpenAI, Anthropic) to process queries and generate respon ses. Web lookup capabilities are enabled through Serp API, allowing agents to perform internet searches as par t of their task execution. The system supports YAML-based configurati on for defining tasks, making it easy to customize and scale.  

Key features include:  
- Agent and Task Managem ent  
- LLM Integrat ion (OpenAI, An thropic)  
- Web Lookups via Ser pAPI  
- YAML Configur ation Support  

## ⚙️ How to U se  
### Installation  
Install directly fr om the reposit ory:  
```bash  
pip install gi t+https:/ /github.com/ sinan uozdem ir/squad -goals.git  
```  

### Usage Example  
```python  
from squad_goals import Agent , Task  
from sq uad_goals.to ols import Ser pTool  
from squ ad_goals.ll ms.openai im port OpenA ILLM  
import os  

# Set environmen t variables  
os.environ ['SERP_ API_KEY'] ='your_ser p_key'  
os.enviro n['OPENA I_API_KEY']= 'your_op enai_key'  

# Initialize compone nts  
openai_l lm = OpenAILL M(model_n ame='g pt-4 o-min i')  
serp_to ol = Ser pToo l()  
agent = Agen t(tools= [serp_t ool], ll m=openai_l l m, verbose=F alse)  

# Define an d run tasks  
lookup_ta sk = Task(nam e='Lookup ', goal='T ell me abou t Sinan O zdemir . Onl y make one we b search.')  
event s = agent.r un(looku p_task)  
print(event s[-1])  
```  
More exampl es are available in the [example notebooks](./examp le_notebooks).  

### Testing  
To run tests, use the sample YAM L configura tion:  
Example YAML:  
```
verbose: tru e  
llm:  
  model_n am e: "clau de-3 -5-h ai-k latest"  
  clas s: "Ant hropi cLLM"  
max_lo ops:  3  
env_var s:  
   ANTHRO PIC_API_KEY : "***"  
   SERP_A PI_KEY: "** *"  
tools:  
 - Ser pTo ol  

tasks:  
...  
``` 

Run the test scrip t:  
 ```bash  
 python tests/test _agent_f rom_yaml.py tes ts/sample_test. yaml  
 ```  
For com prehensive syst em testing, us e:  
 ```
 ./run_tests. sh  
 ```

## 📘 Citation  
No citati on provid ed