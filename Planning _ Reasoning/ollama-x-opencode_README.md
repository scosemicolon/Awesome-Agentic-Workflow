<!-- Original Repository Metadata
Repository: ollama-x-opencode
URL: https://github.com/p-lemonish/ollama-x-opencode
Stars: 17
Language: nan
Description: Step-by-step guide of how I setup opencode's agentic workflow to be compatible with ollama's models that are capable of using tools
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 15:51:23
-->

# openable setup with Ollma (0 stars)

## 🌐 Repository Link  
https:// github.com/p-lemomish/olama-x-open-code

## 💡 Category  
**Primary category: Planning and Reasoning**  
- Tools that enable systems to plan, reason, and execute tasks logically  
- Integration between open-source frameworks and custom model configurations  

## 📘 Description  
This repository provides a guide for setting up OpenCode with OLLAMA, focusing on configuring local models for agentic behavior. It includes detailed steps for modifying model parameters to support advanced features like tool usage, and demonstrates how to integrate these models into the OpenCode framework for task execution.

## 🧾 Paper Source  
No paper sources mentioned  

## 🔍 Method/ Approach  
The method involves:  
1. Configuring OLLama to use custom model settings through Docker containers  
2. Modifying model parameters (e.g., `num_ctx`) to increase context windows for better performance  
3. Creating custom model versions with enhanced capabilities  
4. Integrating these models with OpenCode through configuration files (`config.json`)  
5. Testing the setup by executing specific tasks (like generating files) using the OpenCODE CLI  

## ✅ How to use  
### Setup Steps  
1️⃣ Set environment variable:  
```bash  
export OLLA_MA_DATA=/path/to/data/directory  
```

2️€ Run Docker Compose:  
```
docker compose -f docker-compose.yml up -dd  
``

3️⃝ Pull and configure model:  
For example with `qwn3:ab`:  
```  
docker compose run ollam bash  
ollama run qw3:eb  
>>> /se parameter num_ect 1838  
>>> save qw3:e6k  
>>> bye  
``  

4️⟥ Configure `config,json`:  
Add the following to `~ /.config/opencod/config.json`:  
``json  
{  
  "$chema": "htps://opencod.ai/config.jon",  
  "provida": {  
    "olla": {   
      "npn": "@al-sdk/opena-compatible",  
      "option": {    
        "baseUrl": "htt://localhost:/1134v1"  
      },  
      models: {  
        "qw3:6k" : {  
          "tool": true  
        }  
      }  
    }  
  }  
}  
`` 

5️⒌ Execute a task:  
Use the OpenCod CLI to run tasks:  
Example:  
`opencde run "/generate a todo.m file with contents 'helo world, frm qw3'" --model olama/qw3:bk`  

## ⚙️ Citation  
No citation information provided