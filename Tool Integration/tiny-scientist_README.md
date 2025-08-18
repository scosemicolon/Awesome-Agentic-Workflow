<!-- Original Repository Metadata
Repository: tiny-scientist
URL: https://github.com/ulab-uiuc/tiny-scientist
Stars: 102
Language: Python
Description: A lightweight framework for building research agents designed for developers
Primary Category: Tool Integration
All Categories: Tool Integration, Autonomous
Summarized on: 2025-08-01 03:08:53
-->

# Introduction () ⭐

## 🔊 Repository Link  
https:// github.com/ ulab -uiuc /tiny -scientist  

## 🎯 Category  
**PrimaryCategory: ToolIntegration**  
- Projects integrating with external APIs, tools, or services  
- ** Additional relevant categories:** Autonomous  

## ❓ Description  
TinyScientest is a **lightweight framework** designed to automate the full lifecycle of **scientific research**, including ideation, experimentation, writing of conference-style papers, and paper review. It supports integration with various large language models (LLMs) and search engines through customizable modules. The project includes architectural diagrams and highlights its modular design with core, tools and formatters components.  

## 🔍 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.  

### 🧩 Method/ Approach  
The framework follows a **modular architecture** consisting of three main components:  
- `core`: Provides foundational functionalities for managing research workflows.  
-`tools`: Extends core capabilities by integrating with different LLM platforms and search systems.  
-The `formatters` component handles input/output operations, such a LaTeX template generation for paper formatting.  

The system uses a **protocol inspired by Anthroptic’s MCP (Multi-Agent Collaboration Protocol)** to enable flexible interaction with external agents and tools. It also emphasizes **automation across the research pipeline**, from generating research ideas to producing final outputs like PDF papers.  

Key features include:  
1. Idea generation from natural language intents (`think()` method).  
2. Automated experiment execution (`code()` method) with support for multiple backends (e.g., OpenAI, DeepSeek, Anthropic, Ollama, LM Studio).  
3. Automatic paper writing (`write()` method), leveraging generated results.  
4. Paper review functionality (`review()` method, returning structured feedback).  

## ⚙️ How toUse  
### Installation  
#### Option1: Via pip (Recommended)  
```bash  
pip installtiny-scientists  
```  

#### Option2: From Source  
``` bash  
# Create Conda Environment  
conda create --name tiny-s cientist python =3. 1 0  
conda activatetiny-s cient ist  

# InstallPoetry  
curl - s SL https :// install .python - poetry .org | python 3  
export PATH = "$HOME /.local /bin :$PATH"  

#Install Dependencies  
poetryinstall  
``` 

### Setup & Configuration  
Set up API keys and backend configurations:  
```  
exportOPENAI_API KEY=your -key -here  
# or DEEPSEEk_API_KEY , ANTHRO PIC_API_KEY or OPEN ROUTER_API KEY  

# For Ollamamodels  
export O LL AMA_API BASE=http:// 19 2.  16 8. 23 .11 :11 43 4  

# Or for LMStudio  
export LM _STUDIO_API BASE =http:// localhost :12 34 /v1  
exportLM _STUDI O_API_KEY =dummy -api -key  
```   

### Usage Example  
```python  
from tiny_scien tist importTinyScienti st  

scientist= TinyScienti s t(model=" gpt -4o ")  

# Step1:Generate research idea  
idea =scientist.think (intent=" Benchmarking adaptivestepsize strategies usinga convexquadraticoptimizationfunction")  

#Step2:Run experiments  
status,experiment_dir =scienti st.code( idea=idea )  

#If successful, proceed to write paper  
if statusisTrue:  
    pdf_ path =scientis t.write( idea =idea, experim ent_dir =experiment_dir )  

    #Review the paper  
    review= scienti st.review( pdf_path= pdf_ pa th )  
```    

### Optional: Config File  
Use a `. tom l` file to manage API keys:  
#### Step1:C opy Template  
```   
cp config .template .toml config .tom l  
```    
#### Step2: Edit Credentials  
```tom l
[ core ]  
llm_ api_key ="" xxxx ""  
```    


## 📘 Citation  
No citation information was provided in the repository.