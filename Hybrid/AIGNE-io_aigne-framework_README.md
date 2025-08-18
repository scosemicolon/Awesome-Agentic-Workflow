<!-- Original Repository Metadata
Repository: AIGNE-io/aigne-framework
URL: https://github.com/AIGNE-io/aigne-framework
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Hybrid
All Categories: Hybrid
Summarized on: 2025-07-31 16:00:01
-->

# aigne-framework (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/AIGNE-io/ aigne- framework  

## 🧩 Category  
**PrimaryCategory:** Hybrid  
- Hybridapproachescombiningmultiplemethodologiesortechnologies  

## ✍️ Description  
AIG NEFrameworkisafunctionalAIapplicationdevelopmentframeworkdesignedtosimplifyandacceleratebuildingmodernapplications.Itcombinesfunctionalprogrammingfeatures,powerfulartificialintelligencecapabilities,modulardesignprinciples,andalsointegrateswiththeBlockletecosystemtoofferdeveloperstoolsandresources.Theframeworkincludesanarchitecture diagramthatillustratestheoverallstructureofthesystem.  

## 💡 Paper Source  
No paper sourcementioned  

## ⚙️ Method / Approach  
The AIGNE Framework employs a hybrid architectural approach that integrates functional programming paradigms with AI capabilities. It provides a modular design allowing developers to build scalable applications using TypeScript. The framework supports multiple AI models such as OpenAI,Gemini,Claude,Nova,amongothers,througha flexibleworkflowpatternssystem. It enables workflows like sequential,concurrent,routing,handoff,reflection, and orchestration. Additionally, it includes a secure code execution environment via a sandbox and integrates with the ModelContextProtocol(MCP)forexternalsystemcommunication.  

The framework leverages the Blockletercosystem for deployment and management, offering a comprehensive toolset for developing and deploying AI-driven applications.  

Key components include:  
- **Modularity**: Clear modularity for organized code and easier maintenance.  
- TypeScript support for type safety.  
-- Multiple AI model integration with extensibility.  
--- Flexible workflow patterns for diverse use cases.  
---- Secure code execution in sandbox environments.  
----- Integration with Blocklet and MCP protocols.  

 ## 🚁 How toUse  
### 📦 Installation  
Install via npm, yarn, or pnpm:  

```bash  
npm install@aigne/ core  
```  
```bash   
yarnadd@aignecore  
```   
```bash    
pnpmadd@aingecore  
```  

### 🧾 UsageExample  
Here’s a simple example demonstrating the framework's usage:  

Import necessary modules:  
```ts  
import{ AIAg ent, AIGN E}from"@aigne/cor e";  
import {OpenAIChatMode l}from "@aigneo penai";  
```   

Initialize the AI model:  
 ```ts  
 const{OPENAI_APIKEY}=process.env;  
 constmodel=newOpenAICha tModel({  
   apiKey:OPENAI_APIKEY,  
 });  
```   


Define agents with specific behaviors:  
  ```ts   
 functiontransferTo B(){  
   returnagentB;  
 }  
 constagentA=AIAgent.f rom({  
  name:"AgentA",  
  instructions:"Youareahelpfulagent.",  
  outputkey:"A",   
  skills:[transferTo_B],  
  inputkey:"message",  
 });  

 constagentB=AIAg ent.from({  
 name:"Ag entB",  
 instructions:"OnlyspeakinHaikus.",  
 outputkey :"B",   
 inputkey :"message",   
 });  
 ```  

Create and invoke the AIGNEFramework instance:  
   ```ts    
 constaigne=newAIGN E({model});  
 constuserAgent=aigne.invoke(agent A);  

 constresult1=awaituserAgent.invoke({message:"transfertoagentb"});  
 console.log(result 1);  
 // Output:  
 // {  
 //   B:"Transfernowcomplete,  AgentBishere tohelp.  Whataboutyou,friend?"  
 // }  

 constresul t2=await userAgent.invoke ({message:"It'sabeadyday"});   
 console.log(resu lt2);  
// Output:   
// {  
//   Bsuns hinewarms theearth,  
// Gentl ebreeze whispersoftly,  
 // Nature sings withjoy.  
// }  
```    

### 🛠️ AdditionalUsagePatterns  
Explore different workflow patterns:  
* [Work flowRouter](./example s/workflow-rout er/README.m d)  
* WorkflowSequential  
* Work flowConcurrency  
* W orkflowHandoff  
* Wor kflowReflection  
* Wo rkflowOrchest ration  

## 👨‍💻 Citation  
No citationprovided