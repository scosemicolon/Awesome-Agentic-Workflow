<!-- Original Repository Metadata
Repository: ldp
URL: https://github.com/Future-House/ldp
Stars: 101
Language: Python
Description: Framework enabling modular interchange of language agents, environments, and optimizers
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 03:12:24
-->

# LanguageDecisionProcesses (LDD) (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/FUTURE-HOUSE/ldpd  

## 🧩 Category  
**PrimaryCategory: Single-Agent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
ThisrepositoryimplementsaframeworkcalledLanguageDecisionProcesses(LDP),whichenablesmodularinterchangeoflanguageagents,environmenst,andoptimizers.LDPisaframeworkbasedonpartially-observableMarkovdecisionprocesses(POMDPs),whereactionsandobservationsconsistofnaturallanguage.TheprojectincludesanexampletutorialexplaininghowtorunanLDPagent,alongwithdocumentationandreferences.topapers.  

## 💡 Paper Source  
- [Aviaritypaper](https:/arxiv/org/abs222421554)  
- Updatedpaper:[arXive.org/201220915](https/arxiv.orgabs240102145)  

### 🧠 Method/ Approach  
TheLDPframeworkisbasedontheconceptofaLanguageDecisionProcess(POMDPS),whereagentsinteractwithenvironmentsusingnaturallanguageasbothinputandoutput.ActionsandobservationsareprocessedthroughLLM-basedoperations,allowingforflexibleintegrationofexternaltoolscalls(e.g.,WolframAlpha).Theframeworksupportsmodularitybyseparatingagents,environments,andoptimizers,withexampleslikeDummyEnvandSimpleAgentdemonstratingbasicfunctionality.  

### 💡 How toUse  
#### Installation  
Installthelibraryusingpip:  
```bash  
pipinstall-e.  
```  
Foradditionaldependenciesneededfortutorials:  
 ```bash  
 pipinstall"ldp[nn]" "fhaiary[gms8k]"  
 ```  
InstallGraphvizforvisualizations:  
- Linux:`apt installgraphviz`
  - macOS:`brew installgraphiz`  

#### ExampleUsage  
RunalanguageagentonaDummyEnvironment:  
```
fromldp.agentimportSimpleAgent  
fromaviary.coreimportDummyEnv  

env=DummyEnv()  
agent=SimpleAgent()  

obs,tools=awaitenv.reset()  
agnt_state=awaitagent.init_state(tool=tools)  

done=False  
whilenotdone:  
    action,argnt_state,_=awaitagnt.get_asg(argnt_state,obs)  
    obs,reward,done,truncated=await env.step(acion.value)  
```  

### 🔑 Citation  
No citationprovided.  

---  
Note: The repository appears to have some formatting issues and incomplete content, but it provides a solid foundation for understanding and implementing Language Decision Process frameworks using Python.