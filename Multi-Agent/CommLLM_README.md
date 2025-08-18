<!-- Original Repository Metadata
Repository: CommLLM
URL: https://github.com/jiangfeibo/CommLLM
Stars: 20
Language: Jupyter Notebook
Description: Demo implementation for 《Large Language Model Enhanced Multi-Agent Systems for 6G Communications》
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning, Reflection & Adaptation
Summarized on: 2025-08-01 14:32:52
-->

# LargeLanguageModelEnhancedMulti-AgentSystemsfor6GCommunications(0⭐)

## 🌐 Repository Link  
https:// github.com/jiangefeibo /CommLL M

## 💡 Category  
**PrimaryCategory: Multi-Agentsystem**  
- Multi-agentsystems withmultipleAIentitiesworkingtogether  
- ** Evidence**:Foundkeywords:multi-agent,planning,reflection,evaluation,refinement  
- Additionalrelevantcategories:Planning&Reasoning,Reflection&Adaptation  

## 📘 Description  
ThisprojectintroducesCommLLMaframeworkthatintegrateslarge languagemodels(LLMs)withmulti-agentsystemstoaddresscommunicationtasksin6Gcommunications. Itemploysastructuredapproachwiththreekeycomponents:Multi-AgentDataRetrieval(MDR),Multi-AgentCollaborativePlanning(MCP),andMulti-AgentEvaluationandReflection(MER). Thesecomponentssupportknowledgeenhancement,taskplanning,solutiongeneration,andsolutionimprovementthroughLLMs. Theprojectincludesimplementationfiles,trainingdata,testscripts,andaPDFofthepaper. Animage(SC.png)illustratestheconceptualarchitectureofthesemanticcommunication systemusedasacasestudy.

## 🧾 PaperSource  
- ResearchPaper: [Large LanguageModelEnhanceMulti-AgentSystemfor6GComeunications](https://arxi v.org/ab s/2 310 .07 85 0)  
- JournalReference: IEEEWirelessCommunications (DOI:10 11 09 /MWC 01 6 23 00 60 0)

## ✨ Method/ Approach  
CommLLMisdesignedasamulti-agentsytemthatleveragesLLMsfor6Ccommunicationsbyincorporatingthe followingcapabilities:  
1. **Multi-Agent Data Retrieval (MD R)**: Usescondensationandinferenceagents toretrievethenetworkknowledgefromaknowledgebase,expandingLLMs'knowledgeboundaries.  
2. ** Multi-Agent Collaborative Planning (M CP )**: Employsmultipleplanningagents togeneratefeasiblesolutionsfromdifferentperspectivesbasedonretrievedknowledge.  
3. **Mult i-Agent Evaluation and Reflec tion (MER)**: Utilizesanevaluationagenttoscorethesolutions,whilereflectionandrefinementagentsprovidefeedbackforimprovements.  
TheframeworkisimplementedusingPython,JupyterNotebook, andcustomscriptstestsemanticcommunicationmodelsusingcosinesimilarity.

## ⚙️ How toUse  
1.Installdependencies:  
   - Python3.x  
   ```bash
   pip install torch torchvision torchaudio
   ```
2.Downloadthe repository:  
```bash
git clone https:// github.c om/ji ange feib o/Com mLLM .git
cd CommLL M
```
3.Runthe Jupyter Notebook:  
Open`LLMM AS.ipyn b`inJupyterLaborNotebooktoexecute theimplementation.  
4.Testthe generatedmodel:  
Run`Test_generated_ SC.py`toevaluate theperformanceusingcosine similarity.  
5.Data:  
Trainingdataisavailablein`movielines.txt`.

## 🎓 Citation  
```latex
@ARTICL E{1  06 38 53 3,
author={Ji ang,Fe ibo and Peng,Y ubo and Dong,Li and Wang,K ezh i and Yang,K un and Pan,Cun hua and Ni yato,D usit and Dob re,O ctavi aA. },
journal={IEEEWirelessCommunication s}, 
title={LargeLanguageModelEnha ncedMulti-AgentSys temsfor6 GCommunications}, 
year={2 02 4},
volume={},
number={},
pages={1 -8},
doi={1 2  1  .1  /1  /.M WC .0  6 .2  .0 }
}
```