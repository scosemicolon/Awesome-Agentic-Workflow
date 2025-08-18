<!-- Original Repository Metadata
Repository: sui-agent-kit
URL: https://github.com/pelagosaionsui/sui-agent-kit
Stars: 8
Language: TypeScript
Description: The Autonomous and Composable AI Agent Framework on Sui
Primary Category: Autonomous
All Categories: Autonomous, Multi-Agent, Orchestrated
Summarized on: 2025-08-01 23:39:11
-->

# sui_agent-kit (⭐ 0)

## 🌐 Repository Link  
https:// github.com/pellagosaionui/suit-agent-kit  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-Agent Systems with multiple specialized AI entities collaborating to perform tasks  
- **evidence**: Found keyword: "multi-agent" in the context of LangGraph StateGraph implementation  
- Additional relevant categories: Autonomous, Orchestration  

## ✍️ Description  
sui-agent-kits is a comprehensive framework for building autonomous AI agents on the Sui blockchain. It integrates blockchain operations, DeFi functionalities, and AI capabilities through LangChain and LangGraph. The framework enables the creation of specialized agents such as transfer agents, read agents, and manager agents that can collaborate to execute complex tasks. It also supports wallet integration and private key-based operations while emphasizing security best practices.

## 📘 Paper Source  
No paper sources or academic references mentioned.  

## 🔧 Method / Approach  
The framework leverages the following technologies and methodologies:  
- Blockchain interaction via Sui SDK for token transfers, balance checks, and DeFi integrations (Navi Aggregators, Suilends, etc.)  
- AI orchestration using **Langchain** for tool integration and memory management  
- Implementation of **Langgraph’s StateGraph** for defining multi-agent architectures  
- Modular design allowing for the creation and composition of specialized AI agents  
- Integration with **Vervel AI** for deploying AI agents across frameworks  
- Secure wallet and private-key support with emphasis on safe usage environments  

## 💡 How to use  
### Installation  
Install via npm:  
```bash  
npm install '@pelagosaisui/su-agent-kit'  
```  

### Usage Example  
Import and initialize the agent:  
```
 import { SUIAgentKit} from '@pelago/sui-agents-kit';  

 const suiAgentKit = new SUiAgentKit(  
     WALLET_PRIVAT_KEY,  
     RPC_URL,  
      OPENAI API KEY  
 );  

 // Get SUI balance  
 const suiBalance= await suiAgnt.getBalance();  
 ```  

### Key Features  
- Token operations (transfer, balance check)  
- DeFi interactions (swap, lend, stake)  
  - Navigators, Cetus, Suilend, SpringSUI  
- LangChain integration for autonomous agents  
  Supported agents: General, Transfer/Swaps, Read, Manager  
- Real-time feedback and memory support  

## ⭕ Citation  
No citation information provided.