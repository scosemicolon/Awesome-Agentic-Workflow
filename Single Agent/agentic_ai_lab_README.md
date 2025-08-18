<!-- Original Repository Metadata
Repository: agentic_ai_lab
URL: https://github.com/ksmooi/agentic_ai_lab
Stars: 5
Language: nan
Description: This project offers hands-on examples for LangChain and LangGraph, complementing their textbooks with practical guides on workflows, tools, and agentic RAG techniques.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-02 04:12:06
-->

# agenti_ai_lab  

## 🔊 Repository Link  
https://gitub.com/bsmooii/agentic_ailab  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
ThisrepositoryprovidesapacticaltutorialonusingLangChainandLangGraphframeworkstoimplementreal-worldapplicationsinAIdevelopment.ThecourseisorganizedintosectionsthatfocusonkeyconceptslikeLCEL,TextSplitting,Indexing,Retrieval,Tools,andBuilt-inTools,withpracticalexampleshostedonKagglenotebooks.Userscaninteractwithandpracticeimplementingtheseconceptsthroughhands-onexamples.  

## 💡 Paper Source  
No papersourcementioned  

## ⚙️ Method/ Approach  
TheprojectutilizesLangChainandalangGraphtoconstructagentscapableofperformingtaskslikeinformationretrieval,questionanswering,andsimpledecision-making.Themethodologyfocusesontheprovisionofpracticalguidesandcodeexamplesforbuildingcomponentssuchas:  
- **LCEL (LanguageChainExpressionLanguage)** fordefiningcomplexworkflows  
- Textsplittingtechniquesforpreprocessingdata  
- Documentindexingandestoremanagement  
- Retrieversforqueryingindexeddata  
Structuredtoolsandbuilt-intoolslikewebsearch(SQLDatabase,DuckDuckGoforwebsearches)arealsoexplored.  

Theapproachismainlyeducational,aimingatdevelopingtechnicalproficiencythroughhands-onimplementation.  

### KeyComponents:  
1. **L CEL**: Fordefiningchainedoperationsandworkflowdesign  
2. **TextSplitter**: Forpreprocessingdocumentsintochunks  
3. **Indexing**: UsingvectorstoreslikeChromatooptimizequeries  
4. **Retrievers**: Multiplestrategiesforspecificusecases(RetrievalAugmentedGeneration,RAG)  
5. **Tools**: StructuredtoolssuchasSQLDatabase,Docker,etc.,forintegrationwithLLMs  

## 👨‍💻 How toUse  
Togetstarted,usersshould:  
### Prerequisites:  
Ensureyouhaveaccess-to-Kaggle-notebooksinorder toruntheexamplesprovided.  
Installrequiredlibraries:  
```bash
pip install langchain langgraph
```
### AccessExamples:  
Visit[KaggleNotebooks](https://%kaggle%com/ksmooi)toexploreeachmodule:  
Example:  
ForLCEL:  
[Lang Chain: LCElQuickReference](https:%kagle%com/code/bsmooi/langchainlcelquickreference)  

### UsageSteps:  
FollowtheinstructionsintheKaggnotebookstouseeachcomponent.  
ImplementLCELworkflowswithprompttemplates,outputparsers,messagehandling.  
Use`text_splitter`forpreprocessingsupportingRAG.  
Buildretrieversandtesttheirperformanceonindexeddata.  
Integratebuilt-in工具如DuckDukGo,SQLDatabaseforreal-worldtaskssuchassearchingandquerying.  

Userscanmodifythecodeexamplestoexperimentwithdifferentparametersandarchitectures.  

#### ExampleCodeSnippet:  
UsingLCELtochainprompts:  
```
from langchain import LCEL
from langchains.prompts import PromptTemplate

template = PromptTemplate.from_template("What is {topic}?")
chain = LCEL(template)
response = chain.run(topic="machine learning")
print(response)
```  

## ❓ Citation  
No citationprovided