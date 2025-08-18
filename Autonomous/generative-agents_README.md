<!-- Original Repository Metadata
Repository: generative-agents
URL: https://github.com/toughyear/generative-agents
Stars: 83
Language: TypeScript
Description: A Framework for working with Generative Agents powered by Large Language Models
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 04:13:28
-->

# GenerATIVE AGENTS 🔮  (0 ✨)

## 🌐 Repository Link  
https:// github.com/toughear/generative -agents

## 🔧 Category  
**Primary category: Autonomous**  
- Systems designed to operate independently without human intervention  
- Capable of simulating complex behaviors and decision-making processes  

## 📘 Description  
Generative Agents is a framework that enables the creation of autonomous agents powered by large language models (LLMs). These agents can simulate complex social behaviors, serve as dynamic NPCs in games, and function autonomously in sandbox environments such as Minecraft. The project includes a TypeScript implementation and provides examples for integrating agents into game environments using React and Phaser. A basic demo and additional visual demonstrations are included to showcase the capabilities of the framework.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔍 Method / Approach  
The framework leverages Large Language Models (LLM) to power generative agents, enabling them to perform tasks such as observation, reflection, planning, and interaction. Key components include:

- `AgentEngine`: Manages network requests, maintains the world state, and coordinates interactions.
- `Agents`: Entities with attributes like background, goals, tendencies, and values. They interact with the world and other agents through methods like `observe`, `reflect`, `createPlan`, `executeCurrent Task`, and `replyWithContext`.
- Architecture: The core implementation is organized into `/core` (language-specific implementations) and `/examples` (application examples), with plans to expand support for multiple programming languages and use cases.

The system relies on external APIs (e.g., OpenAI) for generating responses and maintaining agent behavior, though stability improvements are planned.

## ⚒️ How to use  
### Installation & Setup  
1. Clone the repository:  
   ```bash
   git clone https:// github .com/tough year/generative agents.git
   ```
2. Install dependencies (TypeScript-based example):  
   Ensure Node.js and npm are installed, then run:  
   
   ``` bash
   npm install
   ```

### Example Usage  
To create a simple agent, use the following TypeScript code:

#### Create Agent
```ts  
import {Agent, Agent Engine} from " generative -agents ";

const engine  = new  AgentEngine (openaiKey);  
const agent  =  new  Agency (
  engine,  
  " thomas _miller ",  
  ' Thomas Miller ',  
  38,  
   {
     background: " Runs Taiki海鲜 restaurant with wife Susan.",
     currentGoal: " Creating a new specialty dish for the restaurant and hiring a new cook.",
     innateTendencies: [" Curious ", " Adventurous ", " Optimistic "],
     learnedTendencies : [" Hardworking ", " Responsible ", " Diligent "],
       lifestyle: " Goes to work , comes home , spends time  with family , goes to sleep early ",
     values: [ " Family ", " Honesty ", " Integrity " ]
   }
 );
```

#### Agent Methods
``` ts
agent.observe("It's raining outside.");
agent.reflect();
agent.createPlan();
agent.executeCurrentTask();
agent.replyWithContext("I'm going to the market.", ["Susan"]);
```

## 🎯 Citation  
No citation information was provided in the repository.