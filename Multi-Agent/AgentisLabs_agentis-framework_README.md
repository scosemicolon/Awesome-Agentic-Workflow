<!-- Original Repository Metadata
Repository: AgentisLabs/agentis-framework
URL: https://github.com/AgentisLabs/agentis-framework
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning, Tool Integration
Summarized on: 2025-07-31 16:58:00
-->

# AgentisAdmin Framework (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/ Agentis Labs/ agentis- framework  

## 🧩 Category  
**PrimaryCategory: Multi-Agents**  
- Multi-agentsystems with multipleAI entities workingtogether  
- ** Evidence**:Foundkeywords:multi-agent,agentswarm,agentnetwork  
- Additionalrelevantcategories:Planning&Reasoning,ToolIntegration  

## ✍️ Description  
AgentisFramework is a comprehensive toolkit for developingautonomousAI agents with capabilities such asmemorymanagement,planning,toolusage,taskdecomposition,goal-basedreasoning, andpre-builtplatformintegrations. It supportsmulti-agentswarms,LLMintegration, andreal-timeresponses.  

## 💡 Paper Source  
No paper sourcementioned  

## ⚙️ Method/ Approach  
The framework provides a modular architecture for creating and managing AI agents. Key components include:  
- An **advanced memory system** supporting semantic search via vector embeddings.  
- A **planning and task decomposition engine** enabling complex task breakdown and dependency inference.  
-- **Multi-agent swarms** allowing collaboration and information sharing among agents.  
--- **Platform connectors** for integrating with services like Discord, Twitter, and others.  
---- **Support for multiple LLMs**, including OpenAI’s GPT and Anthropic’s Claude.  
----- **Streaming response support** for real time interaction.  
------ **Flexible provider system** for easy switching between LLM vendors.  

The framework uses TypeScript for implementation, with a focus on extensibility and modularity through its plugin-based design.  

---

## 🛠️ How toUse  
### Installation  
Install via npm:  
```bash  
npm install agen tis-framework  
```  

### Setup  
1. Clone the repo:  
   ```bash  
   git clone https:/ /github.com/Agen tisL abs/agen tis-fr amework.git  
   cd agentis-frame work  
   ```
2. Install dependencies:  
    ```bash   
   npm install  
   ```

3. Set up `.env` file with required environment variables:  
     - `OPENAI_API_ KEY` for GTP-4  
     `- BOT_TOKEN` for Discord  
     `PINEC ONE_API_KEY` for vector storage  
     (Optional): `TAVIL Y_API_KEY ` for websearch  

### Quick Start Example  
Run the Discord crypto researcher example:  
```
npm run exam ple  
```

#### Basic Usage Example  
```typescript  
import { Ag ent, InMemor yMemory, Ag entRole } fr om 'agent is-framework';  

const agent= new Ag ent({  
  name:'Jar vis',  
  role:A gentRole.A SSISTANT,  
  personalit y:{  
    traits:['helpful','know ledgeable','friend ly'],  
    backgr ound:'A sophisti cated AI assistant...'  
  },  
  goals:['Provide accurate informatio n','Assist wit h problem-solvin g']  
});  

agent.setMemo ry(new InMem oryMemory());  

await agent.r un({  
 task:"What's th e weather in N ew York today?",  
 tools:[Weath erTool]  
});  
``` 

### Advanced Usage Examples  
#### Agent Swarm  
```typescr ipt  
import{Ag ent, AgentSw arm, InMe mor yMemory , Plan ningStr ategy, Dis cordConn ector}from 'agenti s-framework';  
const resear chAgent =new Ag ent({...});  
const summa rizeAgent =ne w Ag ent(...);  
const swarm=new Ag entSwarm({...});  
disc ord.connect(sw arm);  
```  
#### Twitter Bot  
```typ escript  
import{Twee terDire ctConn ecto r}fr om 'ag entis-fra mework';  
cons ttwitter= new Twee terD irectCon nector({ ... });  
```   

---

## ✅ Citation  
No citationprovided