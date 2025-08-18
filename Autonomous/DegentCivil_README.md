<!-- Original Repository Metadata
Repository: DegentCivil
URL: https://github.com/KingJiongEN/DegentCivil
Stars: 89
Language: Python
Description: A new AI Game Paradigm in Autonomous world. it includes configurations for agents, functional buildings, and equipment, as well as the logic for agents daily behavior and interactions with buildings, equipments...etc.
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 03:49:17
-->

# 🎆 Degent Civ (0 stars)

## 💡 Repository Link  
https:// github.com/KingsJiongen/DegantCivil  

## 🧩 Category  
**Primary category: Autonomous**  
- **Fully autonomous systems** capable of self-directed behavior and interaction  
- Includes **autonomous NPCs**, **dynamic state management**, and **LLM integration**  
**Evidence**: Keywords such as *autonomous*, *NPCs*, *state management*, and *LLM* indicate a focus on autonomous systems  

## ❓ Description  
A sophisticated AI-powered town simulation platform featuring autonomous characters with realistic decision-making abilities, dynamic state transitions, and real-time environmental interactions. The system integrates advanced memory management through vector embeddings, supports flexible building systems, and enables seamless communication with large language models (LLMs). It includes comprehensive documentation, developer guides, and tools for visualization and testing.  

## 🔍 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or documentation.  

---

## 🔄 Method / Approach  
The system employs a modular architecture centered around **autonomously operating agents** that simulate human-like behavior through a combination of **state machines**, **memory systems**, and integration with **large language models** (LLM). Key components include:

- **Autonomous NPCs**: Characters with decision-making logic and behavioral patterns.
- **Dynamic State Management System**: Enables complex interactions and transitions between states based on contextual inputs.
- Vector-based **Memory System**: Uses semantic search and embeddings for efficient retrieval and storage of past experiences.
- Integration with **LLMs** for natural language processing and dialogue generation.
- A **building system** allowing for flexible urban planning and interaction with the simulated environment.
- Utilizes **Milvus** for vector databases and **Redis** for caching and session management.

The system is designed for scalability and extensibility, supporting custom states and additional features via plugins or extensions.

---

## ✅ How to use  
To get started with **Degent Civil**, follow these steps:

### 1. Clone the Repository
```sh
git.clone https:// github .com/King Jiong EN/Deg ent Civil.git
```
Navigate into the project directory:
```sh 
cd Deg ent Civil
````

### 2. Set Up Virtual Environment
``` sh
python3 -m virtualenv v env
source ./venv/bin/ activate  # Linux/MacOS
.\venv\Scripts \activate     # Windows
``

Install dependencies:
``` sh 
pip install --no-cache-dir -r requir ements.txt
``` 

### 3 Start Required Services
#### Milv us (Vector Database):
``` sh  
mkdir - p milv us/{db, minio}  
docker compose - f docker-compose _milvus .yml up - d
`` 

#### Redis (Caching):
```sh  
docker run -d -- name my- redis -p63 79 :6389 redis
```  

### 4 Run the Simulation
``` bash
DEBUG =1 Milvu s=1 py thon main.py 
```

### 5 Access Tools
- View Milv u s UI at http://localhost: 18 00 0  
- Run memory demo:
```bash  
export PYTHON PATH="{project_ path }: $PYTHONPATH"  
export OPEN AI API KEY=your_ api_ key_ here  
python - m app.models. memory
``  

---

### 📦 Project Structure Overview
`` `
Degent Civ /
├── apps /                     # Main app directory
├──── main.py                  # Entry point
├──────── models /              # Data structures
├------------------ services /    # Business logics
├------------------------------- llm /         # L LM integrations
├------------------------------------ utils /      # Helper functions
└------------------------------- config /        # Configurations
`` `

---

## ⚙️ Citation  
No citation information was provided in the documentation or README.  

--- 

## 🖥️ Summary  
**Degent Civilization** is an advanced AI-driven simulation framework focused on creating autonomous, interactive environments with intelligent agents. It combines **autonomy**, **realism**, and scalable design principles to enable rich simulations of towns and societies. The project emphasizes **LLMS**, **vector embeddings**, and modular architecture for flexibility and expansion.