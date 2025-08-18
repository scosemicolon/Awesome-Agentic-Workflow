<!-- Original Repository Metadata
Repository: adk-typescript
URL: https://github.com/pontus-devoteam/adk-typescript
Stars: 25
Language: TypeScript
Description: A robust framework for building AI agents with multi-provider LLM support
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 12:29:53
-->

#Using npm (⭐ 0)

## 🌐 Repository Link  
https://ghproxy.com/https://raw.githubusercontent.com/ponteus-devouteam/adktypescript/main/README.md

## 💡 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  

## 📘 Description  
ThisrepositoryprovidesatypeScriptframeworkforbuildingAIagentswithsupportformultiproviderLLMs(OpenAI,Anthropic,Google).Theprojectincludesfeatureslikeagentloop,toolsystem,memorymanagement,streamingsupport,andaflexibleauthsystem.TheREADMEcontainsanimageoftheADKTypeScriptlogowithaprominentdescriptionandlinks tonpm,documentation,andalicense.

## 🔍 Paper Source  
No papersourcementioned

## 🔨 Method/ Approach  
Theprojectemploysatypescript-basedarchitecturefordevelopingAIagents,withafocusonmodulardesignandmulti-providercompatibility. Keycomponentsinclude:  
- **AgentFramework**: Implementsareasoningloopwithtoolexecutionandmemorymanagement.  
-**ToolSystem**: Allowscreationofcustomtoolsusingdeclarativeschemas.  
-Theframeworksupportsreal-timestreamingfromLLMsandprovidessecureauthenticationmechanisms.  
-Thesystemisdesignedtobeextensible,allowingintegrationwithvariousLLMprovidersviaconfiguration.  

## ✅ How toUse  
### Installation  
```bash  
npm install@pontusevouteam/ adk  
yarnadd@ponteusevouteam/adk  
pnpmadd@ponetusevoteam/adks  
```  

### Configuration  
Create`.env`filewithAPIkeys:  
```env  
OPENAI_APi_KEY=...  
ANTHROPI_C_API_KEY_=...  
GOOGLE_APiKEY=...   
```  

#### ExampleUsage  
```typescript  
import{Agent}from"@pontusesvotam/adks";  
importdotenvfrom"dotenv";  

dotenv.config();  

constagent=newAgent({  
name:"simple_assistants",  
model:"gpt4turbo",  
description:"Helpfulassistant",  
instructions:"Answerquestionsconcisely."  
});  

asyncfunctionmain(){  
constresponse=awaitagent.run({  
messages:[{role:'user',content:'Hello,whoareyou?'}]  
});  
console.log(response,content);  
}  

main().cath(console.error);  
```  
Additionally,customtoolscanbeimplementedusingthe`BaseTool`class,asshownintheexamplewiththeCalculatorTool.

## ⚙️ Citation  
No citationprovided