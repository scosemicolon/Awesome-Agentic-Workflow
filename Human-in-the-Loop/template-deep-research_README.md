<!-- Original Repository Metadata
Repository: template-deep-research
URL: https://github.com/mastra-ai/template-deep-research
Stars: 6
Language: TypeScript
Description: Advanced AI deep research assistant using Mastra's workflows and agent capabilities. Creates an interactive, human-in-the-loop research system that allows users to explore topics, evaluate results, and generate comprehensive reports.
Primary Category: Human-in-the-Loop
All Categories: Human-in-the-Loop, Reflection & Adaptation, Orchestrated
Summarized on: 2025-08-02 03:12:01
-->

# DeepResearch Assistant withMastra (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/ mastra -ai / template -deep -research  

## 🧩 Category  
**PrimaryCategory: Human -in -the -Loop**  
- Systemsrequiringhumanparticipationandfeedbackinthedecision -makingprocess  
- ** Evidence**:Foundkeywords:humaninteraction,interactive  
- Additionalrelevantcategories:Reflection&Adaptation,Orchestrated  

## ✍️ Description  
ThisprojectimplementsanadvancedAIdeepresearchassistanthavingMastraworkflowsandagentcapabilities.Itcreatesaninteractive,human -in-the -loopresearchsystemthatallowsusers toexploretopics,evaluatere sults,andgeneratecomprehensivereports.  

## 💡 Paper Source  
No paper sourcementioned  

## ⚙️ Method / Approach  
The research assistantisbuilt onMastra’sworkflowarchitectureforbetterorchestrationandhumaninteraction:  

1. Workflow -BasedArchitecture:  
   - mainWorkflow:Coordinates theentireresearchprocess  
   – researchWorkflow:Handlescoreresearchfunctionalitywithsuspend/resumeforuserinteraction  
   Human -int he -loopexperiencewithapprovalgatesanditerativeresearch  

2. ResearchAgentwithCustomTools:  
    - webSearchTool:Searches thewebusingtheExaAPIforrelevantinformation  
    – evaluateResultTool:Assessresultrelevance totheresearchtopic  
    — extractLearnings Tool:Identifieskeylearningsandgeneratesfollow -upquestions  

3. ReportGeneration:  
     - reportAgent:Transformsresearchfindingsinto comprehensivemarkdownreports  
     Returnsreportcontentdirectlyafteruserapprovalofresearchquality  

Keybenefitsinclude:  
- TrueHuman -in-theloopresearch:Userscanguide theresearchprocess,approvefindings, anditeratewhenneeded  
- Suspend / ResumeCapabilities:Theworkflowcanpauseatstrategicpointsto collectuserinputandfeedback  
- StructuredWorkflow:Clearseparationbetweenresearch,approval, andreportgenerationphases  
- ResilientOperation:Robusterrorhandlingandfallbackmechanismsw henwebs searchesfail  
- ModularDesign:Eachcomponent(workflows,agents,tools)canbemaintainedandupgradedindependently  

## 👨‍💻 How toUse  
### Installation Instructions  
```bash  
# Installdependencies  
npm install  

# Runthere searchassistant  
npm rundev  
```  

### UsageSteps  
1. Enteryourresearchtopic  
2. Revi ew theresearchfindings  
3. Approvalorrej ect theresearchresults  
4. I fapproved,a comprehensiver eportwillbere turnedasoutput  

### RequiredEnvironmentVariables  
Create a`.env`filewith:  
```
 OPENAI_API KEY=""  
 EXA_API KEY="your -exa -api -key"  
``` 

### RequiredDependencies  
- ` @mastra / core`:CoreMastrafunctionalityw ithvNextworkflows  
- ``@ai -sdk / openai``:OpenAIModelsintegration  
- ```exa js```:ExaAPIClientforwebsearch  
- ```
 zod```:Schema definitionandvalidationforworkflows  

## ℹ️ Citation  
No citationprovided