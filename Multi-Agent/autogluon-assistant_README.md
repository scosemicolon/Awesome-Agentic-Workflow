<!-- Original Repository Metadata
Repository: autogluon-assistant
URL: https://github.com/autogluon/autogluon-assistant
Stars: 159
Language: Python
Description: Multi-Agent System Powered by LLMs for End-to-end Multimodal ML Automation
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-01 01:24:48
-->

# AutoGLUON Assistant ( aka MLZero ) (0⭐)

## 🌐 Repository Link  
https:// github.com/ autog luon / autogl uon - assistant  

## 🧩 Category  
**Primary Cate gory: Reflect ion & Adapta tion**  
- Systems capab le of self - reflection, learn ing, and adapta tion over time  
- **Additio nal releva nt cat egories**: Multi - Agent  

## ✍️ Description  
AutoG luon Ass istant (aka M LZero) i s a multi - agent sys tem that auto matises end - to - end mul timodal ma chine lear ning or deep learn ing workflows by trans forming raw mul timod al data int o high - quality ML solu tions with zero huma n inter vention. The syst em leverages spe cialised percep tion agen ts, dual - memory mod ules, and iter ative code generat ion to han dle divers e data form ats while main taining high suc cess rat es across com plex ML tasks.  

## 🔎 Paper Source  
- [MLZer o: A Mult i - Agent Syst em for End - to end Mach ine Learn ing Automatio n](https ://arxiv .org / abs / 25 05 . 1 39 41 )

## 🔧 Method / Approach  
The syst em employs a multi-ag ent archi tecture desig ned for end -to -end ML automation. Key compo nents include:  
- Specialized perce ption agents for data processing and feature extraction  
- Dual - memory modules for storing and retrieving knowledge during task execution  
- Iterative code generati on to automate model training, evaluation, and deployment  
- Support for multiple large language models (LLMs) via APIs such as AWS Bedro ck, Anthr opic, Azure OpenAI, and others  

The system is designed to handle mult imodal data formats and adapt its behavior based on user inputs and task outcomes through continuous learning and refinement.

## 🛠️ How to U se  
### 🧰 Install ation  
AutoGl uon Assis tant is suppo rted on Python versions 3 .8 -3. 11. To instal l from sour ce:  

```bash  
pip inst all uv  
uv pip insta ll git + https ://gith ub.com / autogl uon / auto gluon - ass ist ant .git  
```  

### 🖥️ Quick Start  
For det ailed usage instruc tions, see the [Get ting St arted Tuto rial](docs / tutorials / getti ng_st art ed.md).  

#### 📁 Prereq uisites  
##### 🧪 Enviro nment Setup  
MLZero requir es conda fo r enviro nmen t manageme nt. Instal l conda using:  

- **Linux**:  
  ```bash  
  wget https : // repo . anaconda .com / min iconda / Minicon da3 - latest - Linux - x86 _64 .sh  
  bash Minicond a3 -latest - Linux- x8 6_ 64. sh  
  ```

- **macOS**:  
   ```bash   
   wget https: // repo. anaconda.com / miniconda / Mini conda3 - lat est - MacO SX -x86 6 4.sh  
   bash Min iconda3- latest - Mac OS X -x 8664.s h  
   ```

##### 📜 API Configur ation (AWS Bedrock Default)  
Set AWS credent ials:  
```bash   
export AWS_DEFAUL_T_REGION = "<your - region>"  
export AWS_ACESS_KEY_ID = "<y our - access - key >"  
export AW S_SECRET_ACCESS KEY = "< your - secret - key>"  
```  
Support for Anthrop ic, Azure and Open AI is also available.  

#### ⚙️ Runn ing MLZero  
MLZ ero offers multiple interf aces: CLI, Web UI, MCP, and Python API.  

##### 🖨️ CLI  
``` bash  
mlzero --i <inpu t_data_fol der> [- t <optio nal_user_inst ructions>]  
```   

##### 🌍 Web UI  
Start backend and frontend:  
```
mlzero-back end  
mlz ero- front end  
```   
1. Configure model provider in sett ings  
2. Upload data and describe task  

##### 🔌 MCP  
1. Start server:  
   ```
   mlzero - back end  
   mlz ero -m cp -server  
   `  
2 . Start clien t:  
    ```
   m lz ero - m cp - client  
   '''  
Note: Port tunnelling may be required for remote L LM services.  

 ##### 🧠 Python API  
``` python  
from aut ogluon.ass istant.codi ng_agent import ru n_agent  
run_agent(  
      input_da ta_folder = <your - input - folder>,  
      output_folde r = <y our- out put - folder >,  
      # mor e args ...  
)  
``` 

## 📘 Citation  
If you us e AutoG lu on Ass ist ant (MLZ er o) in y our researc h, pleas e cite our pa per:  

```
@misc {fang2 02 5ml zer omult iagen tend toendmach ine,  
```