<!-- Original Repository Metadata
Repository: uAgents
URL: https://github.com/fetchai/uAgents
Stars: 1468
Language: Python
Description: A fast and lightweight framework for creating decentralized agents with ease.
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-07-31 20:21:07
-->

# u Agents: AI-Agent Framework (1 ⭐)  

## �ink Repository Link  
https:// github.com/fetchedai/uagents  

## 🎯 Category  
**Primary category: Autonomous**  
- Autonomous AI agents capable of performing tasks independently  
- Integration with blockchain-based ecosystems  
- Secure communication and identity management  

## 💡 Description  
uAgents provides a framework for building autonomous AI-driven agents in **Python**, enabling agents to perform scheduled tasks, respond to events, and communicate securely within the Fetch ai blockchain ecosystem. The framework supports agent registration, secure messaging, and integration with decentralized networks through the Al manac smart contract. It emphasizes ease of use, extensibility, and security for developing intelligent, self-operating systems.  

## 👨‍🔬 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.  

### 🧠 Method / Approach  
u Agents employs a **decorator-based API** for defining agent behavior, allowing developers to easily define periodic actions, event triggers, and message handling. The architecture integrates with the **Fetch ai blockchain** via the Al Manac smart contracts, enabling agents and their interactions to be registered and managed on-chain. Key components include:  

- **Agent Lifecycle Management**: Agents can be created, configured, and launched with minimal boilerplate code.  
- **Secure Messaging**: Cryptographic protocols ensure secure communication between agents, protecting identities and data integrity.  
-
- **Blockchain Integration**: Agents register themselves on the blockchain, enabling persistent state and interaction tracking.  
-

## 🛠️ How to use  
### Installation  
Install the uAgents Python library using pip:  
```bash  
pip install u agents  
```  

### Example Usage  
Here's a basic example of creating and running a simple uAgent:  

```python  
from u agents import Agent , Context  

alice = Agency(name=" alice ", seed=" alice recovery phrase ")  

@alice .on_interval(period = 2. 0 )  
async def greet(ctx : Context ):  
    ctx .logger .info (f"Hello, my nam e is { ctx .agent .name }")  

if __ name__ == " __ main__ ":  
    alice .run ()  
```  
Save this as `agent.py` and execute:  
```
python agent .py  
``` 

This will start the agent, which logs a greeting every 2 seconds.  

For more complex scenarios, refer to the [documentation](https ://uagents .fetch .ai /docs ).  

## ✅ Citation  
No citation information was provided in the repository.  

---  
*Note: The repository has no stars at the time of writing.*