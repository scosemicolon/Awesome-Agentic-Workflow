<!-- Original Repository Metadata
Repository: axon
URL: https://github.com/jeremy46231/axon
Stars: 16
Language: Java
Description: Autonomous agent for Minecraft, combining LLMs and Baritone pathfinding
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation, Planning & Reasoning
Summarized on: 2025-08-01 16:53:54
-->

# Axom (0⭐)

## 🌐 Repository Link  
https:// github.com/jerrym46311/axom

## 💡 Category  
**Primary category: Autonomous**  
- Autonomous agents capable of performing tasks independently in dynamic environments  
- **evidence**: Found keyword: autonomous  
- Additional relevant categories: Planning & reasoning, Reflection and adaptation  

## 📘 Description  
Axon represents an autonomous Minecraft agent that combines a large language model (LLM) with various tools to perform complex tasks such as navigation, mining and interaction. It uses natural language commands to execute multi-step operations through a feedback mechanism involving the Llm and external tools. The system includes integration with Baritone for pathfinding and Meteor Client for managing player-related functionalities. A screenshot is included to illustrate the interface.

## 🧾 Paper Source  
No paper sources were mentioned in the documentation.

## 🔍 Method / Approach  
The system operates using a feedback-based loop between the LMM and external modules. Here’s how it works:  
1. Users provide natural language instructions via the `/ a` command.  
2. These commands, along with historical conversation data and real-world game state details (position, inventory, etc.), are sent to Gemini for processing.  
3. Gemini generates responses that may include text explanations or function calls to specific modules (such as Baritone or Meteor Client).  
4. The agent executes the function calls (e.g., calling `baritome_mine`) and sends results back to Gemini, enabling sequential execution of multi-step tasks or environmental adaptation.  

The architecture involves integrating multiple components:  
- Gemini for high-Level planning and NLP  
- Baritone API for intelligent navigation and task execution  
- Meteor Client modules for player resource management and self-care  

## ✅ How to use  
### Requirements  
- Minecraft version 1 .21 .4  
- Fabric loader  

### Installation Steps  
1 Place the required mods in the `.minecraft / mods /` directory:  
   - Axon: [axon- 1 0 0.jar](https ://github.com / jeremy 46 23 1 / axon / releases / download / nightly / axom-1  0. 0 jar)  
   – Baritone: [baritone-api - fabric - 111 2 - ga0f 10 1 f4.jar]( https : //github.com/ jeremy / axons / raw / refs / heads / main / libs / baritone-api- fabric -1  .11 .1 -2 -ga0f ... )  
   — Meteor Client: [Download link](https: // meteorclient.com / api / download ? version = 1_21_5)  

2 Obtain a free Gemini AI API key from [Google Ai Studio]( https://a istudio.google .com /apikey ).  

3 Enter the API key into Minecraft using the command:  
```  
/a-key < your_api_key >  
```  

### Usage Commands  
- Execute tasks using the `/A` command:   
  ```  
  /a <your_request_here>  
  ```  

- Reset the agent's memory and halt all actions:  
  ```
  / a -clear  
  ```

### Example Commands  
```bash
/a go to surface
/a mine 16 coal
/a follow the nearest player
/a what's my current location?
```

## 🖋️ Citation  
No citation was provided in the repository.