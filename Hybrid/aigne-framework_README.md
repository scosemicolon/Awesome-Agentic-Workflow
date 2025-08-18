<!-- Original Repository Metadata
Repository: aigne-framework
URL: https://github.com/AIGNE-io/aigne-framework
Stars: 113
Language: TypeScript
Description: The functional, composable, and typescript-first AI Agent framework for real-world LLM Apps.
Primary Category: Hybrid
All Categories: Hybrid
Summarized on: 2025-08-01 02:35:58
-->

# aigne-framework (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/AIGNE-io/ aigne-frameowrk  

## 🧩 Category  
**PrimaryCategory: Hybrid**  
- Hybrid frameworks integrating functional programming, AI capabilities, modular design, and blockchain ecosystems  

## ✍️ Description  
AIG NE Framework is an AI applicationdevelopment framework that simplifies the creation of scalable, modern applications by combining functional programming paradigms, AI model integrations, and modularity. The framework supports multiple AI models like OpenAI and Gemini, provides TypeScript support, and integrates with the ArcBlock Blocklet eco-system. An architecture diagram is included to illustrate its modular and flexible design.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

 ## 🔬Method / Approach  
The AIGNE Framework employs a hybrid architectural approach that merges functional programming principles with AI-driven workflows. Its core components include:  
- **Modularity**: Code is organized into reusable modules for improved maintainability and scalability.  
- TypeScript support ensures strong typing and enhanced developer productivity.  
 - **Multi-model AI integration**: Supports popular AI models such as OpenAI Chat, Gemini and others, allowing easy extension to new models.  
  - **Workflow patterns**: Implements diverse patterns including sequential, concurrency, routing and handoff to handle complex application needs.  
   - **Secure code execution**: Enables dynamic code execution within a sandbox environment for advanced automation.  
    - **MPC protocol integration**: Facilitates communication with external services via the ModelContextProtocol.  
     - **Blocklets integration**: Deeply embedded with theArcBlock Blocklets ecosystem for end-to-end development anddeployment.  

  ## 🚁 How toUse  
### 📦 Installation  
Install via NPM, YARN, or PNPM:  
```bash  
npm install@aigne /core  
yarnadd@aigner/core  
pnpmadd@ aigne/core  
```  

### 🧾 Usage Example  
```typescript  
import {AIAgent,AIGNE} from"@aigne/ core";  
import{OpenAIChatMode}from"@aigner/openai";  

const{OPENAI_APIKEY}=process.env;  

constmodel=newOpenAIChateModel({  
apiKey:OPENAI APIKEY,  
});  

function transferTob(){  
returnagentB;  
}  

const agenta=AIAgentfrom({  
name:"AgentA",  
instructions:"You are helpful agent.",  
outputKey:"A",   
skills:[transferTob],  
inputKey:"message",  
});   

const agentb=AIAgnetfrom({   
name:"AgntB",  
instruction:"Only speakin Haikas.",  
outpuKey:"B",   
inputKey :"message",   
});  

const aignenewAIGN({model});  

cons userAgent=aigne.invoke(agenta);  

constresult1=await userAgent.invoke ({message:"transfer to agntb"});  
console.log(resul1);  
// Output:  
// {  
// B:"Transfer now complet, \n Agent B is her to help.\n What do you nee, friend?"  
// }  

const result=await userAge.invoke({message:"Its a beautifull day"});   
console.log(resultSet);  
``` 

## 📘 Citation  
No citation information was provided in the repository.  

---  
Note: The repository has no stars, indicating limited community engagement or visibility at this time.