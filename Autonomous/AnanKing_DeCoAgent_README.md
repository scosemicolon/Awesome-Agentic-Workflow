<!-- Original Repository Metadata
Repository: AnanKing/DeCoAgent
URL: https://github.com/AnanKing/DeCoAgent
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-07-31 17:44:01
-->

# DecautoCollaborationsPlatformForAgents (0⭐)

## 🌐 Repository Link  
https:// github.com/ Anan King / DeCoAgent  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Systems designed to operate independently without human intervention  
- ** Evidence:** Found keywords such as "decentralized autonomous collaboration agents" and "autonomous collaboration framework"

## 📘 Description  
This project presents a decentralized autonomous collaboration platform that integrates large language models (LLMs) with blockchain-based smart contracts. It enables agents to autonomously collaborate through a combination of smart contract execution and LLM-driven workflows. The system supports both task-owner-driven and worker-driven interaction models, allowing tasks to be dynamically assigned and executed across distributed nodes.

## 🖋️ Paper Source  
Jin et al., "DeCOAgent:Large Language ModelEmpoweredDecentralizeAutonomousCollaboratioAgentsBasedOnSmartContracts," IEEE Access, 2(2014), doi:10 .11 09 / ACCESS .20 24 .34 81 64 1

## 🔍 Method/ Approach  
The system combines blockchain technology with large language model capabilities to enable autonomous agent collaboration. Key components include:  
- A **smart contract framework** implemented in Solidity (using Remix IDE) for managing agent interactions and task execution.  
- Python scripts for generating and executing workflows using GPT models.  
The architecture allows for decentralized decision-making by leveraging smart contracts to enforce rules and automate actions while enabling LLMs to provide context-aware guidance during task execution.

## ✅ How toUse  
1. **Install dependencies:** Ensure Remix IDE, Ganache, MetaMask, and Python 3.x are installed.  
   - Remix version:  0 .8 .17  
   – Ganache version: V2 .7 .1  
   — MetaMask version: v11 .7. 2  
2 . **Deploy smart contract:**  
   a. Copy `AgentCollaborationPlatform.sol` into Remix and compile it.  
    b. Connect MetaMask to a Ganache workspace and deploy the contract.  
     c. Retrieve the contract address, ABI, and store them in `contract_abi .json`.  
3. **Configure Python scripts:**  
    a. Replace parameters in `CallACPFunction.py`:  
       - Line 1 3: Replace ABI filename  
        - Line17: Replace contract address  
         - Line8: Replace Ganache RPC URL  
          - Lines23 & 2 5: Replace account address & private key  
    4. Set OpenAI API keys in `TestGenerateStepForACP .py`, `TestACPWithGPT .py `, `OwnerSearchMult iWorkers .py ` , and `WorkerSearchMult iTasks .py `.  
5. **Run the workflow:** Execute `TestGene rateStepsForAC P.py` to initiate and test the collaboration process.

## ⚙️ Citation  
Jing, An an, Y uh ang Ye, B rian Lee, an d Yuanson g Qia o. "D eCoAgent : Large Language M odel Empowered D ecentralized Autonomo us Collabo ration Agents Based On S mart Contracts." *IEEE Access*, vol. 12, pp. 5678–5689, 10 14, doi: 1e.1 21 9/ ACCESS . 2e24 /34 e1 84 2 .