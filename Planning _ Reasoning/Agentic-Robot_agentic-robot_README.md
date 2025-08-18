<!-- Original Repository Metadata
Repository: Agentic-Robot/agentic-robot
URL: https://github.com/Agentic-Robot/agentic-robot
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Autonomous, Orchestrated
Summarized on: 2025-07-31 16:56:49
-->

# Launch Agentic-Robot (0 stars)

## 🌐 Repository Link  
https:// github.com/ Agentic -Robot / agentic -robot  

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- **Additionalsignificantcategories**:Autonomous,Orchestrated  

## 💡 Description  
AgenticRobotisabrain-inspiredframeworkdesignedforvision-language-actionmodelsinembodiedagents. Itaddresseslong-horizonterrestrialmanipulationchallengesbyintroducingStandardizedActionProcedures(SAP),anovelcoordinationprotocolthatstructuresplanningexecutionandverificationphases. Theframeworkcomprisesthreekeycomponents:aLargeReasoningModel(LRM)forsubgoaldecomposition,aVision-Language-ActExecutor(VLA)forgeneratingcontrolcommandsfromvisualinputsa,andaTemporalVerifierforautonomousprogressionanderrorrecoverythroughintrospection. TheprojectincludescodeexamplesforsetupandevaluationontheLIBERObenchmark.

## 📘 Paper Source  
- [ArXivPaper](https:/ /arxiv .org /abs /25 05 .23 45  0)  

## 🔍 Method/ Approach  
ThecoremethodologyrevolvesaroundStandardized ActionProcedures (S AP ), which servesas astructuredworkflowforcoordinatingcomponentinteractionsduringcomplexsequentialtasks. Keyelementsinclude:  
- LargeReasoningModule (LRM):Decomposeshigh-levelinstructionsin tosemanticallycoherentsubgoals.  
- Vision-Language-A ctExecutor (V LA ):Generatescontinuouscontrolcommandsf romreal-tim evisualinputs.  
 - Temporal Verifier :Enablesautonomousprogres sionanderr orrecover yviaintrospectiveassessment.  
Thearchitectureoperatesina closed-loopdesignwithdynamicself-verificationwithoutexternalsupervision.  

## ⚙️ How toUse  
### Prerequisites  
1. Installdependenciesbasedon[OpenV LA ](https://gith ub.com/m oo j ink /openvla- oft ?tab=readm e-ov -file).  
2.InstallLIBEROsimulationenvironmentfollowingitsofficialdocumentation.  

### Setup  
Runthefollowingtoconfigurethebaseenvironment:  
```bash
# Follow OpenV LA installation guide
```
### ExecutionExample  
To runLIBERO-Spatialevals:  
 ```bash
 python experiments/ robot /libero /main.py \
   --model_fam ily openvla \  
   --pretrain ed_checkpoi nt openvla /openv la -7b -finetuned -libero -spatial \  
    --task_suit e_name libero _spatial \
   - -center_cro p True
 ```

### TaskDivisionExample  
UseDeepseek-V 3todecomposetasks:  
 ```
 python experiments /robot /lib ero /ds.py
 ```
Forconvenience,testcasescanbeaddedtomain.pyforhard-codedplans.  

 ## 📜 Citation  
No citationprovided.  

---  
*Note: The repository has no stars and lacks detailed description, but the content suggests strong relevance to planning, autonomous systems and orchestrated architectures.*