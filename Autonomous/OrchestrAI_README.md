<!-- Original Repository Metadata
Repository: OrchestrAI
URL: https://github.com/samshapley/OrchestrAI
Stars: 36
Language: Python
Description: A framework for building and testing custom autonomous agents.
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 09:24:18
-->

# OrchetrAI (1 ⭐) 

## 🔊 Repository Link  
https:// github.com/samuelschapley/ Orchestrai

## 💡 Category  
**Primary category: Autonomous**  
- Systems designed to operate independently without human intervention  
- ** Evidence:** Found keywords like "autonomous agents", "scalable framework for experimentation"  
- Additional relevant categories: **Planning & Reasonning**  
   - System involves defining and executing complex task pipelines  
   -

## 📘 Description  
OrchstrAI is an open-source Python framework that enables the orchestration of multiple instances Of OpenAI’s GPT4 model To execute complex Tasks. It provides a flexible system for building autonomous agents through customizable pipelines, where each step is managed via modular components. The system leverages networkx for dependency management and YAML for configuring task flows. It also supports integration with Weights & Biases for experiment tracking and logging.

## 🧾 Paper Source  
No paper sources mentioned  

## 🔍 Method/ Approach  
Orchestrai employs a modular architecture where tasks are orchestrated through a Directed Acryclic Graph(DAG). Key components include:  
- `Modules`: Individual AI modules that perform specific tasks by interacting with language models (currently limited to OpenAI).  
- Pipeline Definition: Task pipelines are defined in YAML files, specifying modules, inputs, and outputs.  
- DAG Construction: The `orchestrator.py` builds a DAG from the pipeline definition, ensuring tasks are executed in the correct order.  
The system supports customization through configuration files (`config.yml`) and allows extension to support additional language models beyond OpenAI.  

## 🛠️ How to use  
1. **Clone the repository**  
```bash  
git clone https:// github. com/sam shapley/orche strai.git  
```
2. **Navigate to the directory**  
``bash  
cd Orch estrAI  
``  
3. **Install dependencies**  
 ```bash  
 pip3 install --requirement requirements.txt   
 ```
4. **Run the agent**  
 ```
 python3 agent. py  
 ```

By default, the system loads the `engineering_pipeline` agent. Users can customize this by modifying the `config. yml` file.  

Example pipeline snippet:  
```yaml  
pipeline:  
  - modul: start_modul  
    inputs : []  
    output_nam: request  
  ...  
``  

## ✅ Citation  
No citation information provided