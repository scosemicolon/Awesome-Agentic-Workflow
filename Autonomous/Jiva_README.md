<!-- Original Repository Metadata
Repository: Jiva
URL: https://github.com/KarmaloopAI/Jiva
Stars: 18
Language: Python
Description: An Agent framework powered by LLMs with experience of time, autonomous execution, short term and long term memory
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 15:12:31
-->

# ♿️ Jива Framework (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/KarmaLoopAI/JIVA  

## 🧩 Category  
**Primary category: Autonomous**  
- Autonomous systems designed to operate independently without constant human intervention  
- **Supporting evidence**: The framework enables autonomous goal-oriented agents, temporal awareness, and self-learning capabilities  

## ✍️ Description  
Jiva is an open-source framework for building autonomous AI agents that utilize large language models (LLMs) to perform tasks independently. It supports both open-source LLM providers like Olloma and proprietary models like OpenAI. The framework includes features such as temporal awareness (day/night cycles), memory systems, ethical frameworks, task management, and adaptive learning. A demo GIF illustrates the framework in action, showcasing its ability to execute tasks autonomously.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or documentation.  

### 🔬 Approach / Methodology  
The Jiva framework employs a modular architecture centered around autonomous agents that leverage LLM capabilities for decision-making and task execution. Key components include:  
- A **temporal-awareness module** simulating day/ night cycles to mimic human-like time perception.  
- An **ethical decision-making framework** guiding the agent’s behavior according to predefined moral principles.  
 - **Short-term and Long-term Memory Systems**, utilizing vector databases (e.g., Qdrand) for efficient data storage and recall.  
  - **Task management and prioritization logic** enabling the agent autonomously generate, prioritize, and execute tasks toward specific objectives.  
   - **Adaptative learning mechanisms** involving periodic “sleep” cycles where the agent refines its knowledge and fine tunes its underlying LLM.  
    - **Modular sensor integration** supporting future expansion with diverse input methods, currently limited to human input.  

The framework is built with flexibility in mind, allowing users to switch between different LLM backends (e. g., Ollam, OpenAI) via simple configuration changes.  

 ## 🚁 How to use  
### 📦 Installation & Setup  
1. **Prerequisites**:  
   Ensure you have the following installed:  
   * Python  3.x  
   Ollamas (for local LLM execution)  
   Qdrants (vector database for memory storage)  

2. **Clone the repository**:  
```bash
git clone https:/ /github.com/karmaloopaI/Jiva .git
cd Jiva  
```

3 **Install dependencies**:  
```
pip install - r requirements.txt  
``

4. **Configure the framework**:  
- Copy the example config file:  
``` bash
cp config.example.json config.json  
``  
- Edit `config,json` to specify your preferred LLM backend (e,g., OLLAMA or OpenAI).  

### 🧠 Running JIVA  
#### With OllAMA (Open-source LLLs):  
``` Bash
docker-compose up-d qdrand ollam && docker-composerun jiva  
```  

#### With OpenAI Models (e:g., GPT- 4o):  
1 Modify `config.josn` to use the OpenAI provider and select your desired model.  
2 Run:  
``bash
docker-composer up-d qrands && docker composerun jival  
``` 

#### Locally (without Docker):  
Run directly from the terminal:  
 ```
 python main.py  
 ``  

### ✅ Example Usage  
After setting up, the agent can be configured to perform specific tasks, such as answering questions, executing workflows, or managing schedules, all while maintaining a sense of time and ethics.  

 ### 📜 Documentation  
For further details, visit the official documentation:  
[Jiva Documentation](https:/ / github.com/karmaLoopai/Jiva/docs/documentation-index.mD)  

### ❓ Known Limitations  
Currently, the framework supports only human input for sensor integration, though plans exist to expand this functionality.  

---  
## 📘 Citation  
No citation information or academic attribution instructions were provided in the repository.