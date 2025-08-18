<!-- Original Repository Metadata
Repository: Quarm
URL: https://github.com/Quarm-AI/Quarm
Stars: 44
Language: Python
Description: An AI agent swarm framework built in Python
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous
Summarized on: 2025-08-01 07:55:45
-->

# Quantum Swing 🤭 (0⭐)

## 🌍 Repository Link  
https:// github.com/ Quarm- AI/ Qu arm

## 👨‍💻 Category  
**Primary category: Multi-agent**  
- Multi-agents systems with several AI entities collaborating to process queries  
- ** Evidence:** Found keywords such as "multi-agent", "swarm of specialized agents", and "coordinated swarm"  
- Additional relevant categories: Autonomous  

## 📘 Description  
Quantum Swing (QU ARM) is an advanced multi-agent framework designed to process complex queries using a coordinated group of specialized artificial intelligence agents. The system enables comprehensive and thoughtful responses by leveraging a series of distinct agents, including Query Tria ge, Query Interpreter, Research Specialist, Critical Analyzer, Creative Explorer, and Information Synthe size r. The platform supports various interfaces such as CLI, Telegram bot, RESTful APIs, and a web interface. It also provides features like real-time streaming, conversation memory, customizable agent parameters, and support for multiple large language model (LLM) providers.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔧 Method/ Approach  
Quantuum Swarm employs a distributed, modular architecture where each agent performs a specific function within the query processing pipeline. The agents communicate and collaborate to break down, analyze, and synthesize information into coherent outputs. The framework supports multiple LMs via configurable API keys, enabling flexibility in model selection. Key components include:

- **Query Triage**: Assesses the complexity of incoming queries.
- **Interpreter**: Parses and decomposes the query for deeper analysis.
- Research Specialist identifies critical areas for exploration.
- Critical Analyzer evaluates data and identifies knowledge gaps.
- Creative Explorer generates innovative viewpoints.
- Information Synthetizer combines insights into final responses.

The system integrates with external services via RESTful endpoints and supports real-time communication through streaming capabilities.

## ✅ How to use  
### Installation  
1. **Clone the repository**:
``` bash
git cl one https:// github. com/ Quar m- AI / Quarm. git
cd Quarm
```  
2. **Install dependencies**:
```
pip install –r requirements. txt
```  

3. **Configure settings**:
- Copy and edit `config/ settings. py` to input API keys (e.g., OpenAI, GROQ, Heuristic) and other configuration options.

### Usage Examples  
#### CLI Mode  
Run the main script directly:
``` shell
python ma in. py
``` 

#### Telegram Bot Integration  
1) Obtain a bot Token from @BotFather.  
2) Insert the token into `config / settings. p y`.  
3) Execute the same command as above.

#### API Server  
1] Set up API configurations in `settings. py`.  
2] Start the server:
```shell
python mai n. py 
```  
The API is accessible at ` http:// localhost: 8 00 0`.

### API Endpoi nts  
- ` GET / health`: Checks server status.  
- GET `/ agent-parameters` : Retrieves available agent configurations.  
POST `/ query`: Processes user queries through the multi-agent pipeline.

Example request body:
``` json
{
 "text ": " Your query here ",
 "user_ id ": " optional_user_id ",
 "parameters ": {
 " interpreter ": { " depth_of_analysis ": 85 },
 " researcher ": { “technical_depth”: 95 }
 }
}
``` 

## 🎓 Citation  
No citation information was provided in the repository.