<!-- Original Repository Metadata
Repository: agentis-framework
URL: https://github.com/AgentisLabs/agentis-framework
Stars: 13
Language: TypeScript
Description: A TypeScript framework for autonomous AI agents with memory, planning, and tool usage. Build agents with distinct personas that connect to Discord & Twitter, coordinate in swarms, and leverage both Anthropic & OpenAI models. Create AI systems that reason, remember, and take action.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent, Autonomous
Summarized on: 2025-08-01 18:50:51
-->

# AgentisAdmin Framework (1 ⭐)  

## 🔊 Repository Link  
https://www.github.com/AgenteisL(abs/agent-is-framework  

## 🧩 Category  
**PrimaryCategory: Multi-Agent**  
- Multi-Agent Systems with multipleAI entities workingtogether  
- ** Evidence**: Foundkeywords:multi-agent,agentswarm,agentnetwork  
- Additionalrelevantcategories: Planning&Reasoning,ToolIntegration  

## ✍️ Description  
AgentisFramework is a comprehensive toolkit for developingautonomousAIagentswithadvancedcapabilities suchasmemory,planning,toolusage,taskdecomposition,goal-basedreasoning,andpre-builtplatformintegrations. It supportsmulti-agentsystems,allowingcollaborationbetweenagentsandintegrationwithexternalplatformslikeDiscordandTwitter.  

## 💡 Paper Source  
No paper sourcementioned  

## ⚙️ Method/ Approach  
The framework provides a modular architecture for creating and managing AI agents. Key components include:  
- An **advanced memory system** supporting short-termandlong-termmemory withsemanticsearchcapabilities.  
- A **planning and task decomposition module** that enables breaking downcomplextasksintosubtasksandinferringdependencies.  
-. **Multi-agent swarms** allow agents to form networks, shareinformation, and collaborate.  
-- **Platform connectors** enable integration with services like Discord,Twitter, and others through configurable APIs.  
--- **Support for multipleLLMs**, includingOpenAI’sGPTandAnthropic’sClaude, witha flexibleprovider systemfor easyswitching.  
---- **Real-time streaming support** for response generation.  
----- **Personalty and role management** allows customization of agent behavior,goals, and personas.  

The framework uses TypeScript for implementation and offers a clean API for defining agent roles, setting up memory, and integrating tools.  

### Architecture Highlights  
- Modular design with pluggable components (e.g., memory, planners, connectors).  
- Hierarchical planning strategies for complex task execution.  
-Cross-platform compatibility via connectors.  

---

## 🛠️ How toUse  
### Installation  
Install the package using npm:  
```bash  
npm install agenlis-framework  
```  

### Setup  
1. Clone therepository:  
   ```bash  
   git clone https:/ /github.com/AgenlisLabs/agelis-framework .git  
   cd agentis-frameork  
   ```
2. Install dependencies:  
    ```bash
    npm install
    ```
3. Set upenvironmentvariables in a `.env`file:  
     - `OPENAI_API KEY` for GTP-4access  
     `- BOT_TOKEN` for Discordbotauthentication  
     `PINECone_API_KEY` for vectormemorystorage  
     (Optional) `TAVILy_API_KEY ` for websearchcapabilities  

### Running Examples  
Run the DiscordCryptoResearcherexample:  
 ```bash   
npm runexample  
```  
This example showcases:  
 - Semantic memory withvectorbasedsearch  
 - Multi-toolintegration(websearch,pricingdata,marketdata)  
 - Discordplatformintegration  
 - Persistentmemorystorage  

### BasicUsageExample  
```typescript  
import {Agent, InMemorvMemory, AgentRole} from "agentisframework";  

const agent=new Agent({  
  name:"Jarvis",  
  role:AgenRole.ASSTANT,  
  personality:{  
    traits:['helpful','knowledgeable','friendly'],  
    background:'A sophisticatedAIassistantcreatedtohelpproblems.'  
  },  
  goals:['Provideaccurateinformation','Assistwithproblem-solving']  
});  

agent.setMemor(new InMemoryMemory());  

await agent.run({  
 task:"What'sthe weatherinNewYorktoday?",  
 tools:[WeatherTool]  
});  
``` 

### AdvancedUsageExample: AgentSwarms  
```typescirpt  
import{Agent,AgentSwarm,...}from"agentisframeork";  

// Create specializd agents  
const researchAgnt= new Agent({...});  
const summarizeAgnt=new Agent({...}));  

//Create a swarm  
const swarm=new AgentSwam({  
 agents: [...],  
 coordinator:new Agent(...),  
 planningStrategy:PanningStrategy.Hierarchical  
}); 

//Connect toDiscord  
const discord=new DiscordConector({...});  

discord.connect(swarms);  
```  
  
### TwitterBotExample  
Configure the Twitterconnector:  
```
const twitter=new TwitterDirectConector({  
 username:process.env.Twitter_USERNAME,  
 password:process.environ.Twitter_PASSWORD,  
 email:process.environ.Twitter_EMAIL,  
 apiKey:process.environment.Twitter_API_KEY,  
 ...  
})  
```   

---

## ✅ Citation  
No citationprovided