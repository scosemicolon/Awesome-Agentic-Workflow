<!-- Original Repository Metadata
Repository: TGCNet
URL: https://github.com/ZhuohuiZhang/TGCNet
Stars: 8
Language: Python
Description: This is the official implementation of [AAAI'25 Oral] accepted paper: Bridging Training and Execution via Dynamic Directed Graph-Based Communication in Cooperative Multi-Agent Systems.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-02 00:10:53
-->

# T GCNet ( Transformer-Based GraphCoarseningNetwork ) (0⭐)

## 🌐 Repository Link  
https:// github.com / Zhuoh uiZhang / TGC Net

## 💡 Category  
**PrimaryCategory: Multi -Agent**  
- Multi -agent systems withmultiple AI entitiesworkingtogether  
- ** Evidence:**Foundkeywords:multi -agent  
- Additionalrelevantcategories:Reflection&Adaptation

 ## 📝 Description  
ThisprojectimplementsTGCNeta transformer-basedgraphcoarseningnetworkdesignedforcooperativemulti -agentsystems. Itfocusesondynamicdirectedgraph-basedcommunicationto bridge trainingandexecutionprocesses. TheprojectincludesPyTorchcodefortrainingandevaluatingonbenchmarkssuchasStarCraftMulti -AgentChallenge(SMAC), LevelBasedForaging(LBF), andHallway. A diagramillustratesdynamicgraphconstructionandcoarsenprocessduringagentinteractions.

## 📘 PaperSource  
- [Bridg ingTrainingandExecutionviaDynamicDirectedGraph-BasedCommunicationinCooperativeMulti -AgencySystems](https ://arxiv .org / abs /24 08 .07 39 7v 2) (AA AIOral20 25)

## 💼 Method / Approach  
TGC Netemploysa transformer -basedarchitectureforgraphcoarse ning, enablingdynamicadjustmentofcommunicationgraphsamongagents. Theapproachconstructs directedgraphs dynamicallybasedonagentinter actions, allowingforadaptivecommunicationpatterns. Thismethodfacilitatesefficientinformationexchangewhilemaintainingscalabilityincomplexmulti -agentscenarios. Keycomponentsincludecustomneurallayers,mixernetworks, andenvironmentwrappersbuiltupontheEPy MARLframework.

## ✅ How toUse  
### Installation  
1. Clonerepository:  
```bash  
git clonehttps:// git hub.com /Zhu ohuiZ hang /tgc net .git  
cd t gcnet  
```  
2. Set up environment:  
 ```bash  
 conda create - n tgc net python= 3. 11  
 con da activate t gc net  
 pip install - r requirements .txt  
 ```  

### Usage  
#### Training  
``` bash  
python src / main .py -- alg -config = tgcet -- env -config= sc2 withenv_args.map _name= " corridor"  
```  

#### SupportedTasks  
|Environment|ConfigFile|ExampleCommand|  
|-----------|---------|--------------|  
 |SMAC|config / envs / sc2.yaml |`--env -config=sc2withenv_args .map_name= "2s vs_1 sc"` |  
 |LBF|config/envs / gymma.yaml | `-- env - config = gymma withenv _args.time_limit =25env_args.key= " lbforaging : Foraging -11 x11 -6 p -4 f -v2 "` |  
|Hallway|config/ envs/h allway.yaml | --env - config= hallway |

## 🧾 Citation  
PleaseconsidertociteourpaperifyoufindTGC Nethelpfulinyourresearch:  
```
 @inproce edings{ zhang2 02 4 bridging ,  
 title ={ BridgingTrainingandExecut ionviaDynamicDirecte dGraph -BasedCommunicationinCoo perativeMulti -Age ntSystems },  
 author ={ Zhang,Zhuohu iandHe,BinandCheng,BinandLi,Gang},  
 booktitle ={ Proceedings of theAAAIConferenceonArtificialIntelligence },  
 year ={2005},  
 address ={ Philadelphia,Pennsylvania,USA }  
 }
```