<!-- Original Repository Metadata
Repository: AIxBio/AgBioML-Challenge
URL: https://github.com/AIxBio/AgBioML-Challenge
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Reflection & Adaptation, Autonomous
Summarized on: 2025-07-31 16:07:20
-->

# Agenci BioMLChallenge + AutoBiOML Framework (V0)  (0⭐)

## 💡 Repository Link  
https:// github.com/AIxBio/AgBiOMLC halle nge  

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- **Evi dence**:Foundkeywords:planning,criticalreviewcycles,taskanalysis  
- Additionalrelevantcategories:Reflection&Adaptation,Autonomous  

## ✍️ Description  
Thisrepositoryhosts theAgBioM LChallenge,a competitionto developAIagents thatcan solvec omplexbiomedicalmachinelearningchallenges throughplanning,application, andcriticalreviewcycles. It alsoincludesAutoBioMLFramework,anautonomousagentframeworkforbiomedicalMLthat enablesteams ofAIagents tocollaborativelysolvecomplexbiomedicalchallenges viaplanningandimplementation. Theprojectfeaturesmultiplechallenges such asagepredictionfromDNAmethylationdata,breastcancerdetection,moleculeactivityprediction, etc.  

## 🔍 PaperSource  
No paper sourcementioned  

## ⚙️ Method/ Approach  
TheAutoBioM LFramewor kemploysa multi-agentarchitecture where two teams ofAI agents collaborate:  
- TeamA(Planning): Includes PrincipalScientist,BioinformaticsExpert, andMLExpert forstrategicoversight,domainexpertise, andmethodology.  
- Te amB(Implementation): ComprisedofImplementationEngineer andDataScienceCritic forcodeexecution andqualityassurance.  

TheframeworkusesHydraforconfigurationmanagement andsupportspublic/privateevaluation systems mirroringrealMLcompetitionworkflows. It allowsusers toconfiguremodelselection,maxiterations, andenable/disablepublicevaluation.  

Keyfeatures include:  
1. Task-specificchallenge directories withpredefineddatasets(e.g.,DNAmethylationdata,SMILES,EMimages).  
2. AutomatedoutputorganizationusingHydradirectorymanagement.  
3. SupportforLLMslikeGPT-4OviaAPIkeys.  
4. Dry-runvalidation andquicktestrunmodes.  

### TechnicalWorkflow:  
**1. PlanningPhase:** TeamAanalyzestaskandcreatesimplementationplans.  
**2. ImplementationPhase:**TeamBdevelopsandsolvesproblem.  
 **3. Completion:**Agent-createdmodelis evaluatedagainstpublicandprivatedatasets.  

 ## 🚘 How toUse  
### Installation  
1.InstallUVpackage manager(recommended):  
```bash  
curl -LS Sf https:/ /astral .sh/uv /install.sh |sh  
```  
2.Cloneandsetup:  
``` bash  
git clonehttps://githu b.com/A IxBio/ AgBioM LC ha llenge.git  
cd AgBi oML-C hal len ge  
uv sync  
```  

### SetupAPIKeys  
Create`.env`filewith:  
```
OPENAI_A P I_KEY =your_open ai_key  
ANTHRO PNIC_API_KEY =y our_anthro pnic_key  (Optional)  
PERPLEXIT Y_API_KEY=y our_p erplexi ty_key  ()Optional)   
```  

 ### BasicUsage  
Runthechallenge:  
 ```bash  
 autob iom l task_dir =chal lenges/0 1_basi c_epi gen eti c_cl ock  
```   
Runwithdifferentmodel:  
 ```
 autob iolm task_dir=c hall enges/ 01_b asi c_e pi gen etic _cl ock model =g pt-4 o  
```   

Customconfiguration:  
 ``  
 autob io ml task_dir chal leng es/0   1_base c_epi gene tic_clock model gpt- 4o max_iterati ons=1 5  
``` 

### Development&Testing  
Dryrunvalidation:  
 `autobi oml task_dir chall enges/0     1_basic_epi genet ic_clock dry_r un=tr ue`  

## 💾 Citation  
No citationprovided