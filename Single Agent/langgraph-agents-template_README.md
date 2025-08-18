<!-- Original Repository Metadata
Repository: langgraph-agents-template
URL: https://github.com/panaversity/langgraph-agents-template
Stars: 87
Language: Python
Description: Starter template to build multi agent systems
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 03:58:23
-->

# VerticalAI Agents StarterTemplate (0⭐)

## 🌐 Repository Link  
https:// github.com/ panaversivity/langgraph -agents -template  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
ThisrepositoryprovidesastartertemplatefordevelopingverticalAIagentsusingLangGraph. Itincludesadirectorystructurewithprototypingnotebooksinthe"prototypes"directoryandfinalagentsinthesrcdirectory. TheprojectsupportsbothlocalsetupwithuvandDocker-baseddeploymentthroughacomposefile. ItalsoincludestheabilitytouseGoogleGeminiinsteadofOpenAImodels.  

## 💡 PaperSource  
No papersourcementioned  

## 🔧 Method/ Approach  
TheprojectutilizesLangGraph, aframeworkforbuildingagent-basedsystems, tocreateverticalAI agents. Itemploysa modulararchitecturewhereprototypingisdoneinnotebooksfolderwhilefinalimplementationisinthesrcfolder. TheapproachsupportsmultipleLLMsincludingOpenAIandGoogleGeminitroughconfiguration. TheuseofDockeranduvpackageallowseasysetupanddevelopmentenvironmentmanagement.  

### KeyComponents:  
- **LangGraphServer**: Runsusingeitherlocalsetupordockercontainer.  
- ConfigurationManagement: AllowsswitchingbetweenLLMslikeGPT-4OandGemini-Flash.  
-- **DockerCompose**: Simplifiesdeploymentandtestingwithautomatedcontainers.  

---

## 🛠️ How toUse  
### LocalSetup  
1. Install`uv`PackageManager:  
   ``` bash  
   pipinstalluv  
   ```
2. CloneRepository:  
    ``` bash
    gitclonehttps://ghp_...@github.com/pavnersity/langraph-agents-tempate.git
    cdlanggraph-ag ents-template
    ```
3. Create`.env`File:  
     ``` bash 
     cp.env.example.env
     ```
4. SetUpVirtualEnvironment:  
      ``` bash   
      uvvenv
      source.venv /bin/activate  
      ```
5. InstallDependencies:  
       ``` bash    
       uvrun  
       ```
6. RunLangGraphServ er:  
        ``` bash     
        uvpipinstalllanggraph-cli  
        uvrunlanggraphup  
        ```
   - EnsureDockerisrunningbeforeexecutingthisstep.  
   - Iferrorsoccur,pruneDockercontainerswith:`docker systemprune`.

### DockerDeployment  
1.CloneRepository:   
   ``` shell  
   gitclone https:// github. com/panaver sity/langgr aph-agents -template.git  
   cdlanggrap h-agents-templat e  
   ```
2.BuildandRunContainer:  
  ``` shell
  dockercomposeup -d  
  ```
3.AccessLanggraphStudio:  
Visit [https:// smith.langchain. com/studio/ thread?baseUrl= http%3 A%2 F%2 Fl27 .0. 0. l:81 23](https://%20smith.lang chain.com/st udi o/t hread ?baseU rl= http %3A %2F %2Fl27.%200. %20 0 .1:8 12 3) toviewyourgraph.  
4.MakeChanges:  
Updatefileslocallythenredeploywith:  
``` shell
dockercompos edown  
dockercomposeup-d  
```
5.ChangeModeltoGemini(Optional):  
Edit`configuration.py`atline26:  
Change  
``` python  
default="open ai/gpt -4o",  
```  
To  
```python  
default= "google_gen ai/gem ini-1 .5 -flash",  
```

---

## ✅ Citation  
No citationprovided