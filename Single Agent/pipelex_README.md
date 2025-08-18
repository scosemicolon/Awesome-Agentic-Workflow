<!-- Original Repository Metadata
Repository: pipelex
URL: https://github.com/Pipelex/pipelex
Stars: 52
Language: Python
Description: Pipelex: open-source language for AI Agents to create and run repeatable AI workflows
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 06:59:48
-->

# 📘 Table ofContents (0⭐)

## 🌐 Repository Link  
https:// github.com/Pipelx/pipe lex

## ✅ Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## 🧾 Description  
PipelexisanopensourceframeworkforbuildingrepeatableAIworkflowsusingmodular"pipes".Itallowsthecreationofstructured,knowledge-processingpipelineswhereeachpipecanutilizedifferentLargeLanguageModels(LLMs)andguaranteessystematicoutputs.PipelexusesTOMLsyntaxtoenablereadable,shareableworkflowdefinitions,idealfordevelopers,businessprofessionals,andAIcodingagents.

## 📘 PaperSource  
No papersourcementioned  

## 🔍 Method/ Approach  
Pipelextakesaprogrammingapproachtoworkflowdesignbyenablingusers todefinepipelineswithmodularcomponentscalled"pipes."EachpipeisanindependentunitthatprocessesinputdatausingdifferentLLMs,ensuringpredictableandstructuredoutputs.Theframeworksupportssequential,parallel,andsub-pipeliningoperations,allowingcomplexknowledge-transformationsfromsimple,reusableblocks. ItemploysTOMLasitsconfigurationlanguage,whichenhancesreadabilityandcollaborationamongstteamsmembers.

## 💡 How toUse  
### Prerequisites  
EnsureyouhavePythoninstalledalongwiththe necessarydependencies.  

### Installation  
InstallviaPyPI:  
```bash
pip install pipelex
```  

### QuickStartExample  
DefineapipelineusingTOMLin`pipeline.toml`:  
```tom
[ concept ]
Buyer= "Thepersonwhomadethepurchase"
Purchase DocumentText= "Transcribtofareceipt,invoice,ororderconfirmation"

[ pipe.extract_buye r ]
PipeLL M= "Extractbuyerfrompurchasedocument"
inputs= { purchase_ document_text= "Purchase Document Text" }
outpu t= "Buy er"
ll m= "llmt oextractinfo"
prompt_templat e= """
Extractthefirstandlastnameofthebuyerfromthispurchasedocume nt:
@purchas edocumenttext
"""
```  

Runthepipeline:  
```
pipelex run pipeline.toml
```  
ThisexampledemonstrateshowtousePipelextoprocessdocumentstodeterminebuyerinformationusingaconfiguredLLM.

## ⭕ Citation  
No citationprovided