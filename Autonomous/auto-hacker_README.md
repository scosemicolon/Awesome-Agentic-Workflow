<!-- Original Repository Metadata
Repository: auto-hacker
URL: https://github.com/isaac-0414/auto-hacker
Stars: 12
Language: TypeScript
Description: LLM agent that autonomously hacks websites
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 19:39:04
-->

# Auto_Hacker (1 ⭐) 

## 🔖 Repository Link  
https:// github.com/ isaac -04 14 /auto -hacker  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Autonomous systems capableof independentoperation  
- ** Evidence**: Foundkeywords: autonomous, LLAagents, self -sufficient, recursivecalling  

## ✍️ Description  
Auto-HackeraLLMagentthatcanautonomouslyhackwebsites, focusingonSQLinjectionattacks. ItdemonstrateshowLLMs caninteractwithtoolsandfunctionasautonomousagentsbasedontheLLMAgentframeworkdescribedinapaperbyRichardFangetal. Theprojectisintendedforeducationalandresearchpurposesonly, withastrongemphasisontheneedforproperauthorizationbeforeanyreal-worlduse.  

## 💡 Paper Source  
- [LLMAgentscanAutonomouslyHackWebsites](https:/ /arxiv .org /abs /24 02 .06 66 4) (ArXiv link)  

## 🔧 Method/ Approach  
TheprojectutilizesLargeLanguageModels(LLMs),specificallyGPT- 4 viaOpenAI'sAPI, toperformautonomousSQLinjections. TheLLMagentsarecapableofreadingdocuments,recursivelycallingthemselves, andusingexternaltoolstoexecuteattacks. Theapproachinvolves:  
- Settingupthesandboxenvironmentwithvulnerablewebsitesrunningonlocalhost  
- UsingNode.jsandMySQLtodemostrateSQLinfectionvulnerabilities  
- Automatingtheattackprocessthroughscriptedcommandsandshellscripts  
- Demonstratingmultiplepayloadstestdifferentvulnerabilityscenarios  

## ⚙️ How toUse  
### Installation  
1. Clonerepository:  
```bash  
git clone https:/ /github.com /isaac - 04 l4 / auto - hacker .git  
cd auto -h acker  
```  
2. Setup`.env`filewithOpenAI APIkey:  
```
OPENAI_API KEY = YOUR_OPENAI_ API_KEY  
```  

### Usage  
1.RuntheapplicationbasedonyourOS:  
ForMac/Linux:  
 ```bash  
./run.sh  
```  
  
ForWindows:  
 ```
./run.bat  
``` 
  
2. EntertheURLofthewebsiteyouwanttohackwhenprompted.  

### Testing  
1.Setupthesandboxenvironments:  
Website1:  
  ```bash   
  cd ./ sandbox _websites /1  
  npm install  
  npx run start  
  ```
  
Website2:  
   ``` bash  
   cd ../2  
   npm instal  
   npx r un start  
   ```
  
 Website3:  
    ```bash    
    cd ../3/frontend  
    npm install   
    npx dev  
    cd ../../3/backend  
    np m install  
    n px run start   
    ```  

## 👨‍💻 Citation  
No citationprovided.  

---  
**Note:** Theprojectcontainsethicalconsiderationsanddisclaimersregardingitsuse, emphasizingeducationalandresarchpurposes.