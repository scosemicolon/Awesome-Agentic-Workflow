<!-- Original Repository Metadata
Repository: agentic-robot
URL: https://github.com/Agentic-Robot/agentic-robot
Stars: 11
Language: Python
Description: The official repository for paper: Agentic Robot: A Brain-Inspired Framework for Vision-Language-Action Models in Embodied Agents
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Autonomous, Orchestrated
Summarized on: 2025-08-01 20:00:30
-->

# Launch Agentic-Robot (0 stars)

## 🌐 Repository Link  
https:// github.com/ Agentic -Robot / agentic -robot  

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- ** Additionalrelevantcategories**: Autonomous,SystemsOrchestration  

## 💡 Description  
AgenticRobotisabrain-inspiredframeworkdesignedforvision-language-actionmodelsinembodiedagents. Itaddresseslong-horizonterrestrialmanipulationchallengesbyintroducingStandardizedActionProcedures(SAP),whichgoverncomponentinteractionsduringcomplexsequentialtasks. Theframeworkincorporatesalargereasoningmodel,tavision-language-actionexecutor,anda temporalexaminer, enablingautonomousprogressionanderrorrecoverythroughintrospectiveassessment. Anillustrativeflowdiagramisprovidedtoexplaintheoverallarchitectureandworkflow.

## 📘 PaperSource  
- [ArXivPaper](https:/ /arxiv .org /abs /25 05 .23 45  0)  

## 🔍 Method/ Approach  
Theprojectemploysa three-componentarchitecture:  
1. **LargeReasoningModel(LRM)**: Decomposeshigh-levelinstructionsincoherentsubgoals.  
   - Utilizeslanguage-modelingtechniquesforstructuredtaskdecomposition.  
   
2. **Vision-Language- ActionExecutor(VLA)**: Generatescontinuouscontrolcommandsbasedonreal-timevisualinputs.  
    - Integratesvisionandlanguageprocessingwithactionexecution.  

3. **TemporalVerifier**: EnablesautonomouserrorreCOVERYviaintrospection.  
     - Assessesprogressandidentifieserrorswithoutexternalsupervision.  

TheframeworkoperatesonaSAP-drivenclosed-loopdesign,allowingdynamicself-verification. ItbuildsontopofOpenVLaandevaluatesperformanceontheLIBERObenchmark, achievingstate-of-theartresults(79 .6%successrate).  

## ⚙️ How toUse  
### Prerequisites  
- Installdependenciesfrom[OpenV LA](https ://github.com /mooj ink /openvla- oft ?tab=read me -ov -file)  
- SetupeLIBEROsimulationenvironmentasdescribedinitsdocumentation  

### QuickSetup  
```bash
# Clone the repository
git clone https:// github .com /Agentic - Robot /agentic - robot 

# Navigate to the root directory
cd agentic- robot 
```

### TrainingPipeline  
#### StageI: TaskDecomposition  
```python  
python experiments /robot /libero /ds.py  
```

#### StageII: ExecutionEvaluation  
Navigate toevaluationdirectory:  
``` bash  
cd ./ experiments / robot / libero /  
```
Runevaluationscripts:  
- LIBERO -Spatial  
``` python  
python main.py \  
  -- model_family openv la \  
-- pretrained_checkpoint openvla /openvla-7 b -finetuned -libero - spatial \  
 -- task_suite_name libre o spatial \   
-- center_crop True  
```  
-LIBERO -Object  
```  
pythonmain.py \   
  --mode l_famil y openvla \  
   --pre trained_checkpoi nt openvla /openvl a-7B - finetuned-libe ro -object \  
    --task_suit e_name libero_ object \  
     --center_cro p True  
```  

- LIBER O - Goal  
``` 
python main .py \  
      --model_fam ily openvla\  
       --pretra ined_che ckpoint openvla/ openvla- 7b -fin etuned - libero -goal \  
        --task_su ite_name libero _goal \   
         --center_cr op True  
 ```  

## ✅ Citation  
No citationprovided.