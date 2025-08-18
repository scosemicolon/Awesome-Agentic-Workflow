<!-- Original Repository Metadata
Repository: legion
URL: https://github.com/muellerberndt/legion
Stars: 120
Language: Python
Description: Scrappy assistant that automates web3 bug hunting workflows. Tracks ongoing bug bounties and launches autonomous agents that can perform arbitrary tasks.
Primary Category: Autonomous
All Categories: Autonomous, Tool Integration, Planning & Reasoning
Summarized on: 2025-08-01 02:22:48
-->

# Legion (<0 �洙)

## 🌐 Repository Link  
https:// github.com/mmuellerbernt/legions

## 💡 Category  
**PrimaryCategory: ToolIntegration**  
- Projects integrating with externaltools, APIs or thirdparty services  
- ** Additionalrelevantcategories**: AutonomousPlanning &Reasoning  

## 📘 Description  
Legion isaAI-drivenframeworkthatautomatesWeb3bughuntingworkflows. Ittracksongoingbugbountiesandcontestsandlaunchesautonomousagentscapableofperformingarbitrarytasks,suchasassessingcoderevisionsandevaluatingon-chainandoff-chainevents. Theframeworkprovidesasecurityresearcherbaseforcustomizingagentcapabilitiesandimplementingproprietarystrategies. KeyfeaturesincludeTelegramchatbotinterface,Immunefibountydataauto-sync,EVMproxytracking,filesearch,vectorsearch,PRreview,andsemgrepscanning.

## 🧾 Paper Source  
No paper sourcementioned  

## 🔍 Method/ Approach  
Legionservesasabaseframeworkwithmodulararchitectureallowingextensionsthroughcustomizableagents. ItsapproachcombinesautomationwithAI-drivenreasoningtoanalyzeblockchaincodeandidentifypotentialbugs. Thecoremethodologyinvolves:  
- AutomatingdatacollectionfromexternalsourceslikeImmunefe  
- Utilizingvectorsearchandregexforcodeanalysis  
- Integratingsemgrepforstaticcodeanalysisandfuzzing  
- Supportingautonomousagentexecutionthroughscheduledorondemandtasklaunches  
- ProvidingaTelegraminterfaceforinteractivequeryprocessing  

## ✅ How toUse  
### Installation  
1. Set up aTelegrambot  
2. ConfigurePostgreSQLdatabase  
3. ObtainnecessaryAPIkeys  
4. Followinstallationinstructions([InstallationGuide](docs//installation.md))  

### UsageExample  
Starttheserver:  
```bash  
./legions.shserverstart--loglevelINFO  
```  
Syncbountydata:  
```
/immunenefisilent  
```  

Interactiveusageexample:  
1.Requestfilesearch:  
`/file_search'usingSignatureUtilforbytes'`  
2.Querydatabaseforproxydetails:  
(`/db_query'{"from":"assets","select":["is_proxy","implementation_id"],"where":[{"field":"id","op":"=","value":4978}]}'`)  

### KeyCommands  
- `/file_search`: Searchcodeforstrings  
- `db_query`: Querydatabaseforassetdetails  
- Semgrepintegrationforstaticanalysis  

## ⚙️ Citation  
No citationprovided