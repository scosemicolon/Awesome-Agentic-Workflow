<!-- Original Repository Metadata
Repository: babyagi-2o
URL: https://github.com/yoheinakajima/babyagi-2o
Stars: 315
Language: Python
Description: the simplest self-building general autonomous agent
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-07-31 23:34:13
-->

# babyaggi-2O (0⭐)

## 🌐 Repository Link  
https:// github.com/ yoheina kajima /babyagi- 2 o

## ✅ Category  
**Primary category: Autonomous**  
- Self-sustaining agents capable of iterative learning and adaptation  
- **Key evidence**: The project emphasizes "self-building autonomous agents", "iteratively build tools", and "solve tasks without manual intervention"

## 📘 Description  
BabyAGi-20 is an experimental implementation of a minimalistic autonomous agent designed to iterately construct and refine its capabilities to accomplish user-defined objectives. It builds upon the principles of BabyAGi, focusing on dynamic function creation and registration rather than persistent storage. This allows the agent to adaptively develop new functionalities as needed while maintaining compatibility with existing frameworks like BabyAG i 2 for tool persistence.

## 🧾 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.

## 🔍 Method/ Approach  
The system employs a combination of natural language processing (NLP) and automated function generation to enable autonomous task execution. Key components include:

- **Autonomous Function Creation**: Uses large language models (LLMs) to generate and register new functions dynamically based on user input and task requirements.
- Integration with `lit ellm` for flexible model selection and tool calling across various providers (OpenAI, Anthro pic, etc.)
- **Iterative Learning**: The system continuously evaluates outcomes, handles errors, and refines strategies to improve performance over time.
- Package management for automatic dependency resolution when new tools are introduced.

This approach enables the agent operate independently, adapting to new challenges without direct human oversight.

## 💡 How to use  
### Prerequisite  
- Python >= 3 .7  
- pip package manager  

### Installation  
```bash
git clone https ://github.com /yoheina kjima /bab yagi- -o.git  
cd babyagi -2o  
```

### Create a virtual environment (optional but recommended)
```bash  
python3 - m venv ven v  
source venv /bin /activate  (Linux/macOS)  
venv \Scripts\ activate (Windows)  
```
### Install dependencies  
``` bash  
pip install lit ellm  
````

### Set up environment variables  
Option 1 (Temporary):  
For macOS/Linux:
```bash   
export LITE LL M_MODEL = gpt- 4  
export OPENA I_API_KEY = your -openai -api -key  
`````  
For Windows (CMD):
``` cmd  
set LITE LLM_MODEL =gpt -4  
set OPENA_I_API_KEY=y our -opena i -api key  
```\`  
For PowerShell:
``` powershell  
$env :LITELL M_MODEL ="gpt 4"  
$ env :OPENAI API KEY = "your openai api key"  
``

Option 2 (Persistent):  
1. Install python-dot env:
``` bash
pip install python -dotenv  
``  
2. Create a `. env` file with:
```  
LIT ELLM_MODEL =gp t-4  
OPENAI _API_KEY =your -open ai -api-key  
``  

### Run the application  
```  
python main .py  
`` 

### Task Execution  
When prompted, describe the task the agent should perform. The system will then autonomously create and utilize tools to achieve the objective, providing progress updates throughout the process.

## ⚙️ Citation  
No citation information was provided in the repository.