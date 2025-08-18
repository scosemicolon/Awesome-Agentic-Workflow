<!-- Original Repository Metadata
Repository: clickclickclick
URL: https://github.com/BandarLabs/clickclickclick
Stars: 480
Language: Python
Description: A framework to enable autonomous android and computer use using any LLM (local or remote)
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-07-31 22:28:33
-->

# Clickclickclick (0 ✨)

## 💡 Repository Link  
https:// github.com/BanderLabs /clickclickclick  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independent operation  
- ** Evidence:** Found keywords:"autonomous"

## 📘 Description  
ClickClickClick is a robust framework that enables autonomous control of Android devices andrecomputers using any Large Language Model (LLM), whether local or remote. The tool supports multi-platform operations, including both Android and macOS, and provides flexible interfaces such as CLI, REST API, Python API, anda web-basedGradiointerface. It leverages screenshot-based element recognition and allows customizable execution parameters for precise task automation. A visual representation of the framework's capabilities is included in the README.

## 🖋️ Paper Source  
No paper sourcementioned  

## 🔍 Method/ Approach  
Clickclickclick employs a combination of natural language processing (NLP) and computer vision techniques to enable autonomous task execution. The system uses LLMs for planning and decision-making, while another LLM or algorithm handles element detection from screenshots. The framework abstracts away the complexity of interacting with devices by providing high-level APIs and command-line tools. It supports multiple LLMproviders like OpenAI,Gemini,Anthropic, and Ollamalocal models, allowing flexibility in choosing the best model for specific tasks. The architecture includes modules for task execution, model integration, and user interface management, making it adaptable for various use cases ranging from simple automation to complex workflows.

## ⛑️ How toUse  
### Installation  
To install the package directly:  
```bash  
pip install	git+https:/ /github.com /BandarL abs/clickcl ickclick.git  
```  
For development purposes:  
1. Clone the repository:  
   ``` bash  
   git clone https:/ / github.com / BandarLab s/clickclic kclick  
   cd clickclickclic  
   ```
2. Install dependencies:  
    ```bash  
    pip install - e .  
    ```

### Setup  
Set up the required API keys for the chosen LLM provider:  
- OpenAI: `export OPENAI_ API_KEY="..."`  
- Anthropic: `expor t ANTHRO PIC_API_KEY ="..."`   
- Gemini: `expor t GEMIN I_API_KEY = "..."`  

### Basic Usage  
Run a task from the command line:  
```
click3	run "open	Gmail	and check	for new messages"  
```

#### Advanced Usage  
Specify platform and model configurations:  
`click3	 run "op en	calculator	and compute 	25	* 4 7" \  
  --platfor m=andro id \  
   --plan ner-m odel=o penai \  
    --find er-mode l=g emin i`  

#### Web Interface  
Launch the Gradio-based web interface:  
`
click 3	gradio  
`  

This provides real-time feedback, task monitoring, and model configuration options.  

#### Python API  
Integrate with custom scripts:  
from clickclic kclic k.config import	get_config  
from	clickclickclick. planner.task import	execute_task  
from	clic kcklick. utils import get_ex ecutor, get_plan ner, get_fi nder  

config =	get_config("andro id", "ope nai",	"gemin i")  
execut or = get_execu tor("androi d")  
planner	= get_planner("ope n ai",	config,	executor)  
finder =	get_finder("gemin i",	config ,	executor )  

success =	execute_t ask("open the weath er app", executor,	planner, finder , config)  

#### REST API  
Start the server:  
uvicorn	api:app	--host 	0. 0 .0 . 0 -- port 8 00 0  

Send requests via curl:  
curl - X POST " http://localhost :80  0  /execute" \   
  - H "Conten t-Type: applicat ion/json" \    
  - d '{  
    "tas k_prompt":	"open calculator",  
   	"platform":	"a ndroid",  
     "plann er_model":	"os openai",  
      "finder_m odel":	"g emini"  
  }'  

## ✅ Citation  
No citationprovided