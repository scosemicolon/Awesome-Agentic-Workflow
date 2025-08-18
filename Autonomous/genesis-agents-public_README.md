<!-- Original Repository Metadata
Repository: genesis-agents-public
URL: https://github.com/genesis-computing-ai/genesis-agents-public
Stars: 7
Language: Python
Description: AI Data Agents for the Enterprise.  Multi-agent framework to create autonomous Data Agents for Data Engineering, Data Operations, and Deep Analysis that can interact via Slack, Email, Teams, Web, and GSuite.
Primary Category: Autonomous
All Categories: Autonomous, Multi-Agent
Summarized on: 2025-08-02 01:49:18
-->

# Genesis Agents Public - Overview  (0 stars)

## 🌐 Repository Link  
https:// github.com/ genesis-com puting- ai/ genesis-agents-p ublic  

## 🧩 Category  
**Primary Cat egory: Autonomo us**  
- Systems designed to operate independently without human intervention  
- Capable of self-management, decision-making, and task execution  

## ✍️ Description  
This repository provides open-source implementation for the Genesis BOTS system, which enables the creation and management of autonomous agents (GenBots). The system supports various components including a central server, a StreamLit-based user interface, and a Python-based API for interacting with the agents. It's intended for developers looking to build and test agentic workflows, with support for different deployment modes such as developer mode, package mode, and Snowflake-native deployment.  

## 💡 Paper Source  
No paper sour ce mentioned  

## 🔧 Method / Approach  
The Genesis system employs a modular architecture consisting of three main components:  
1. **Genesis Server**: Manages bot lifecycles, handles client interactions, monitors data sources, and executes tasks autonomously.  
2. **StreamLit UI**: Provides a web-based interface for configuring and managing the system and interacting with GenBot s.  
3. **API Layer**: Offers a Python REST API for integrating with external applications, allowing users to create, configure, and control GenB ots programmatically.  

The system leverages Python for backend logic, utilizes virtual environments for dependency management, and supports deployment across multiple platforms including local setups and cloud environments like Snowflake.  

Key features include:  
- Autonomous task execution  
- Integration with external data sources  
- Customizable agent configurations  
- Support for multiple deployment scenarios  

## ⚙️ How to U se  
### Prerequisit es  
- Python ³.1₀ or higher  
- Git for cloning the repository  
- Virtual environment setup (optional)  

### Setup Options  
#### **Setup A - Developer Mode**  
1.Clone the repository:  
```bash
git clone https:/ /github.com/g enesis-bots/g enes is-bots .git  
cd genesis-b ots  
```  
2.Set up a virtual environment:  
On Linux/macOS:  
```
python -m ven v venv-genbot s && source ven v-genb ots/bin/activat e  
```   
On Windows:  
 ```
python - m venv ven v-gbots & & venv -g bots \ Scripts \ activa te  
```    
3.Install dependencies:  
 ```bash  
 pip install – r requiremen ts.txt  
 ```  

#### **Setu p B - Package Mode**   
1.Create a working dir ectory:  
 `mkdir genesis-b ot s && cd genesis -bots`  
2.Setup virtual envir onment (same as above)  
3.Instal l via pip:  
`pip install genesis -b o ts`  

#### Setup C - Snowflak e Native App  
1.Follow Setup A to get the API examp les.  
 2.Configure Snowflake access using JWT token s (refer to documentation for details).  

### Running the Server  
After setup, start the server with:  
  ```bash
  python run_server.py  
  ```

### Using the API  
Run example scripts included in the repository to interact w ith the system.  

### UI Access  
Launch the StreamLit app to manage bots and perform direct interactions.  

 ## 📜 Citation  
No citation provid ed