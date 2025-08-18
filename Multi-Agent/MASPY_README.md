<!-- Original Repository Metadata
Repository: MASPY
URL: https://github.com/laca-is/MASPY
Stars: 10
Language: Python
Description: A Python Framework for Multi-Agent Programming with Machine Learning
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-01 21:06:08
-->

# MASPy (0⭐)

## 🌐 Repository Link  
https:// github.com/lACA-IS/MASPy

## ✅ Category  
**PrimaryCategory: Multi-Agents**  
- Multi-Agent systems withmultiple AI entitiesworking together  
- ** Evidence**: Foundkeywords:multi-agent, BDIparadigm, agents, communication, performativeacts  

## 📘 Description  
MASPy is a Python framework designed to simplify the developmentof Multi-AgentSystems (MAS) based onthe Belief-Desire-Intention (BDI) paradigm. It provides an abstractionlayer for modelingagents andtheir environment, allowing agents to maintain beliefs, objectives, andplans. Agents can communicatethrough acts ofspeech (performatives), such as asking, telling, commanding, or teaching. The framework uses aKnowledge Query ModelLanguage to facilitate inter-agent communication. A logo image is included, though no detaileddiagrams or visual guides are described in the README.

## 🧾 Paper Source  
MASPY :Towards theCreation of BDi Multi-AgentSystemsw, WESAAc 2 02 3  

## 🔍 Method / Approach  
MAS Py implements the BDi paradigm, where agents operate based on three core components:  
- *Belief*: Represents the agent's knowledge about the world.  
- Desire: Reflects the agent’s goals or wants.  
 - Intentions: Define how the agent intends to achieve its desires.  

The framework supports:  
 - Agent communication via performative acts (e.g., ask, command).  
 - Modeling of beliefs, desires, and intentions through distinct classes.  
  - Environment interaction and perception during plan execution.  
   - A Knowledge QueryModel Language for structuring communication.  
    - Typing improvements and error handling for better debugging.  

It also includes features like environment plan management and intention mechanisms, aiming to provide a flexible and extensible platform for developing complex multi-agent systems.

## 💡 How toUse  
### Installation  
Install using pip:  
```bash  
pip install mas py-ml  
```  
Update existing installation:  
 ```bash  
 pip install mas p y-ml --upgrade  
```  

### Usage  
Import the framework:  
```
from mas py import *  
```  
  
This single import grants access to all necessary modules and functionalities.  

### Requirements  
- Python 3 .12 or higher  

### Notes  
- The API may undergo significant changes in the future.  
-- Distributed execution is not currently supported.  
--- Performance metrics are not yet measured.  

## ⚙️ Citation  
No citationprovided. However, the project references a paper titled *"MASPY:Towards theCreationof BDI Mult i-Agent Systems"* presented at WESA AC 2o23. For proper citation, refer to the conference proceedings or contact the authors directly.