<!-- Original Repository Metadata
Repository: CraftEnv
URL: https://github.com/Tencent-RoboticsX/CraftEnv
Stars: 14
Language: Python
Description: A flexible Multi-Agent Reinforcement Learning (MARL) environment for Collective Robotic Construction (CRC) systems
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Multi-Agent, Autonomous
Summarized on: 2025-08-01 17:40:14
-->

# TheCraftEnv Environment(0 �洙)

## 🌐 Repository Link  
https:// github.com/Tencen-RobotricsX/CrafEnv

### 🧾 Category  
**PrimaryCategory: Reflection&Adaptation**  
- Systemscapableofself-reflection.learning,andadaptationovertime  
- **Evidenc**:Foundkeywords:learning,multi-agentreinforcementlearning  
- Additionalrelevantcategories:Multi-Agent,Autonomous  

## 📘 Description  
CraftEnvisaflexibleMulti-AgentReinforcementLearning(MARL)environmentforCollectiveRoboticConstruction(CRC)systems,writteninPython.Itprovidesasimulationenvironmentforresearchingmulti-agentcooperationanddecision-makinginroboticconstructiontasks.TheenvironmentsupportsvariousalgorithmssuchasIQL,MAPPO,QMIX,QTRAN,COMA,VDN,andoftenusedwithPyMARLandEPy MARLframeworks.  

## ✍️ PaperSource  
@inProceedings{zha o20 23c raftenv,   
  title ={CraftEnv:AFlexibleCollectiveRobot icConstructionEnvironmentforMulti-Agent Reinforcem entLearning},   
  author ={Zhao,RuiandLiu,XuandZhang,Yizh engandLi,MinghaoandZhou,ChengandLi,ShuaiandHan,Lei},   
booktitle ={2013InternationalJointConferenceonAutonomousAgentsandMulti-agentSystems(AAMAS}),   
year ={2 02 3},   
}  

## 🔍 Method/ Approach  
CraftEnvisdesignedtofacilitate researchonmulti-agentreinf orcementlearningincollectiveroboticconstructiontasks. Itusesa modulararchitecturethatallowsusers toconfiguredifferentalgorithmsandenvironments. Thesystemsupportsmulti-agentcooperativecontrolthroughvariousMARLas,includingQMIX,IQL,MAPPO,etc. Theenvironmentincludesseveralpredefinedtaskscorrespondingtodifferentconstructiongoals,suchasmulticar(multitask),multiccar2(freebuilding),andflag(breakingbarriers). UserscantrainandtesttheiragentsusingthesetasksandevaluateperformancebasedonresultsstoredintheResultsfolder.  

### 🚁 How toUse  
#### Installation Instructions  
1. Clone the repository:  
   ```bash  
   git clone https:// github. com/Tenc en-Robot icsX /Cra ftenv  
   ```
2. Install dependencies using pip:  
    ```bash
    cd CraftEnv
    pip install - e .
    ```

#### Running Experiments  
1.Navigate to the PyMARLDirectory:  
     ```bash    
     cd PyMAR L
     ```
2.Run the main script with desired configuration:  
      ```bash     
      python src/main. py --config= qmix -- env-config= multicar
      ```

### 📂 Supported Algorithms and Environments  
- Algos: IQL,M APPO,Q M IX,Q TRAN,COMA,V DN  
- Env s: multicar (goal-conditioned), multicar 2 (free-building), flag (breaking-barrier)  

### 💾 Model Saving and Loading  
- Save models: Set `save_ model=True` in the configuration.  
- Load models: Use `checkpoin t_path` to resume training from a specific timestep.  

#### Results Storage  
All results are saved in a `Results `folder, including trained models stored in subfolders named `models`.  

## 💡 Citation  
@ inProceedings {zhao 2  0  2   3 craftenv,    
  title = {CraftEnv :A Flexible Collective Robot ic Construction EnvironmentforMulti-Ag ent ReinforcementLearning},    
  author = {Zhao ,Rui andLiu ,Xu andZhang ,Yizh en g andLi ,Mingh ao andZhou ,Cheng andLi, Shua i andHan ,Lei },    
  bookt itle = {20   2    3 InternationalJointConference onAutonomousAg ents andMulti-agentSys tems (A AMAS )},    
 year = { 2       0   } ,    
}