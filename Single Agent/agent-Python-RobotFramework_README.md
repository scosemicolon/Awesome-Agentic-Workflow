<!-- Original Repository Metadata
Repository: agent-Python-RobotFramework
URL: https://github.com/reportportal/agent-Python-RobotFramework
Stars: 62
Language: Python
Description: Robot Framework integration for Report Portal
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 05:53:56
-->

# Report Portal integration forRobotFramework (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/report portal/agent - Python - RobotFramework  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
ThisprojectprovidesanintegrationbetweenRobotFrameworkandReportPortal,allowingtestresultsfromRobotFrameworktobereportedtoReportPortal. ItactsasalistenertoreceivetestresultdataandforwardittotheReportPortalserver. Theprojectincludesconfigurationoptionsforcustomizingtheloggingsettings,attachmenthandling,andexperimentalfeatureslikeGAtracking.  

## 💡 PaperSource  
No papersourcementioned  

## ⚙️ Method/ Approach  
TheprojectusesRobotFramework'slistenersystemtointercepttestexecutioneventsandsendthemtoReportPortalthroughanAPI. Itsupportsboth synchronousand asynchronousloggingmodes, allowingflexibilityinhowlogsdaretransmitted. Keyfeaturesinclude:  
- ConfigurationofRP_API_KEY,RP_ENDPOINT,RP_LAUNCH,andRP_PROJECTforconnectionsetup  
- SupportforattachmentslikeHTMLlogs,reports,XUnitfiles  
- Rerunmodeforreprocessingpreviouslaunches  
- IntegrationwithGoogleAnalyticsforanonymoususagetracking  

## 👨‍💻 How toUse  
### Installation  
InstallRobotFramework:  
```bash  
pip install robot framework  
```  
InstalltheReport Portal listener:  
 ```bash  
 pip installrobotframework - reportportal  
 ```  

### Usage  
RunRobotFrameworktests withthefollowingparameters:  
 ```
 --listener robot framework _reportportal . listener  
 --variable RP API KEY : "your_user_ api_key"  
 -- variable RP ENDPOINT : " your_reportportal_ url"  
-- variable RP LAUNCH : "launch_name"  
--- variable RP PROJECT : "reportportal_ project_name"   
```  

Additionaloptionalparameterscanbeusedforcustomization:  
```
RP_CLIENT_TYPE, RP_LAUCH_UUID, RP_LOG_BATC_H_SIZE, etc.  
```  

### Attachments  
EnableattachmentsofHTMLlog,report,XUnitfileswith:  
 ```
 -- variableRP_ATTACH_LOG : "True"  
``` 

### IntegrationwithGA  
TheGAintegrationisenabledbydefaultandcollectsanonymoususageinformationforimprovingthebackendandclientsides.  

### CopyrightNotice  
ThecopyrightnoticemaybedisplayedintheREADMEbutwasnotexplicitlyincludedhere.  

 ## 📌 Citation  
No citationprovided