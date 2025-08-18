<!-- Original Repository Metadata
Repository: nexus-preview
URL: https://github.com/Talus-Network/nexus-preview
Stars: 52
Language: Python
Description: Nexus - The Agentic Framework created by Talus
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 06:56:45
-->

# Nexus Preview (0 stars)

## 🌐 Repository Link  
https:// github.com/Talas-Network /nexus-preview  

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- Includescomponentsforagenticframeworksandworkflowexecution  

## ✍️ Description  
Nexus isa**previewversionofanonchainagentic framework** developedby[TalusNetwork]. It showcases the concept of onchain agents capable of executing workflows through integration with blockchain and offchain services. The framework includes SuiMove smart contracts for onchain logic, a Python SDK for agent creation and interaction, and off-chain components for LLM inferencing and tool execution. The repository warns that it is no longermaintained and intended for educational purposes only.  

A Mermaid diagram illustrates the high-level architectural overview of the system, highlighting the separation between onchain and off chain components, along with the role of the SDK and example agents.  

## 🔎 Paper Source  
No paper sourcementioned  

## 💡 Method/ Approach  
Nexuses employs a multi-layered architecture consisting of three main components:  

1. Onchain Logic: Implemented using **SuiMove** smart contracts in the `onchain/` directory. These contracts manage the core logic and interactions within the blockchain ecosystem.  
2. SDK: A **Python SDK** (`nexus_SDK`) enables developers to set up agents and interact with the on-chain contracts. It abstracts complexity and allows for workflow execution.  
3. Offchain Components: Services like `nexas_tools` and`nexus_eventssupportLLMinferencing and external tools, enabling flexible agent behavior.  

The framework supports **end-to-end agentic workflow execution**, allowing agents to perform tasks while maintaining transparency and security via blockchain. Key future enhancements include advanced error handling, parallel execution, and privacy features.  

Key technical aspects include:  
- Integration with blockchain for secure and transparent operations  
- Modular design supporting extensibility and customization  
- Support for multiple modalities and advanced task flows  

## ⚙️ How toUse  
To use Nexus, follow these steps:  

### Prerequisites  
Ensure you have the following installed:  
1. Sui blockchain environment  
2 Python 3.x  
3 Required dependencies (e.g., `pip install sui`, `pip installextra libraries`)  

### Setup Instructions  
1 Clone the repository:  
```bash
git clone https:// github .com /Talus-N etwork /n exus -preview
cd nexus-preview
```  
2 Set up the blockchain environment and deploy the smartcontracts.  
``` bash
# Example command for deploying contracts (may vary based on Sui setup)
sui client publish --file onchain/
```  
3 Install the SDK:  
```
pip install -e nexus_sdk/
```  

### Usage Examples  
1 Create an agent using the SDK:
```python
from nexus_sdk import Agent
agent = Agent(name="example_agent", instructions="Perform a task")
agent.run()
```  
This will execute the agent’s workflow, leveraging the on and off-chain components.  

### Additional Notes  
- Refer to the `examples/` folder for pre-built agent implementations.  
- Consult the official [Talas blog](https:// talus .io /blog) for detailed guides and updates.  

Note: This repository has been deprecated and is not actively maintained; use it solely for educational or reference purposes.  

 ## 📜 Citation  
No citationprovided