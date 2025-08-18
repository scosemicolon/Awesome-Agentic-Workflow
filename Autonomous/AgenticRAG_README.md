<!-- Original Repository Metadata
Repository: AgenticRAG
URL: https://github.com/vikrambhat2/AgenticRAG
Stars: 6
Language: Jupyter Notebook
Description: Agentic RAG pipeline where autonomous agents collaborate for document-grounded responses.Using CrewAI, the agents operate in a structured, multi-step workflow to ensure accurate and controlled outputs. 🚀
Primary Category: Autonomous
All Categories: Autonomous, Human-in-the-Loop
Summarized on: 2025-08-02 03:29:44
-->

# 📘 AgenticRAg (0⭐)

## 🖇️ Repository Link  
https:// github.com/Chri solande/ Agentic RA G

## 💡 Category  
**PrimaryCategory: Human-In-The-Loop**  
- Systemsrequiringhumanparticipationandfeedbackinthedecision-makingprocess  

## 📘 Description  
AgenticRA G is anintelligent systemthatcombinesretrievalwithgenerativeAItoprovideaccurate,contextually-richresponsesfromliteraryandhistoricaltexts. Theprojectusessemanticsearch,documentretrievals, andcontextanalysis togenerateknowledge-groundedanswers. Itfeaturesa modulararchitecturewithcomponentslikequestionrouter, documentretriever, andRAGgenerationchain. TheREADMEincludescodeexamplesforinstallationandusage,alongwithaprojectstructureoverview.

## 🗂 Paper Source  
No paper sourcementioned

## 🔧 Method/ Approach  
Ag enticRAGemploysa Retrieval-Augment edGeneration(RAG)approach,whichintegratessemanticsearchwithgenerativemodels. Thekeystepsinclude:  
1. Queryprocessingtounderstandintent  
2. Semant icsearchusingvectorembeddingsforretrievingrelevantpassages  
3. Contextanalysisandcompressionofretrievedcontent  
4. Generat ionofcoherent,responsesthroughaRAGworkfloworchestratedbychains.py  
Thearchitectur eincorporatesFAISSforscalablesearchandmodularcomponentssuchasretrievers,graders, andpromptengineeringutilities. Italsoallowsintegrationwithexternalwebsearchwhenneeded.

## ⚙️ How toUse  
### Prerequisit es  
- Python3. 8+  
- Langch ain0. 3 .25+  
-Langgraph0.   4.  3+  
-Languagechainopenai0.    3  .16+  
-langchaincore0.     3   .59  
- Git  

### InstallationSteps  
```bash  
# Clone ther ep ository  
git clonehttps:// git hub.com/ Chri solan de/ Agent icRAG. git  
cd Agenti cRAG  

# Createandactivatavirtualenvironment(recommended)  
python - mvenv venv  
source v env /bin/activate # OnWindows: v env \Scripts\ activate  

# Installdependencies  
pip install- rrequirements.txt  

# Copy.env.exampleto.envandaddyourAPIkeys  
cp . env.example . env  

# Runtheapplication  
python modules/ main.py  
```  

### UsageExamples  
``` bash  
# Interactivemode(default)  
pyth on modules/ma in.py  

# Singlequerymode  
python modu les/ ma in.py--query"WhataremajorthemesinFrankenstein?"  

# Verbm odeforintermediateprocessingsteps  
python module s/m ain.py--verbose  

# Explicitinteractivemodewithverboseoutput  
python mo dules/ main. py--interactive--verbose  
```  
Agent icRA Gcanbeusedthrough:  
- **Pyt honAPI** - Forintegrationwithotherapplications  
-**Interactivenotebook** - Foreditingandexplorationwithvisualizations  

## ⭕ Citation  
No citationprovided