<!-- Original Repository Metadata
Repository: MultiAgent-Systems-StarCraft2-PySC2-Raw
URL: https://github.com/thefirebanks/MultiAgent-Systems-StarCraft2-PySC2-Raw
Stars: 9
Language: Python
Description: Code to do multi agent systems research on StarCraft II. It contains methods to deal with the Raw Interface from the SC2 API, which has not been officially adapted for Python. This means that, the programmer can now access the objects at the game and the 2D original representation of the map
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 22:32:56
-->

# Multi Agent Systems - StarCraft II - Spring AI Research (0⭐)

## 🌐 Repository Link  
https:// github.com/thedefense/multia gent-systems-starcraft2-pysc2-raw  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
ThisrepositorycontainscodeforinteractingwithStarCraftIIusingthePySC2library,specificallyfocusedonrawinterfaceoperations. ItincludesmodificationsandextensionsofSirajRaval'soriginalcode,aimingtoenhanceobservationandactionhandlinginrawformat. Theprojectisno longeractivelymaintained,withrecommendationtouseanalternativeavailableathttps://git hub.com/Dento sal/python-sc 2.  

## 🔍 Paper Source  
No paper sourcementioned  

## 💡 Method/ Approach  
TheprojectbuildsonthePySCI2APItoenableinteractionwithStarCraf tII'srawinterface. Keymodificationsinclude:  
- `observation_raw()`methodforretrievingrawobservations  
-`isAvailable()`methodtocheckactionavailability  
-Transformationsforrawactionsandcommands  
-Enhancedsupportforrawcommandexecutionthroughmethodslike`cmd_raw_unit()`and`cmd_ raw_map()`  
-Generalizedusageofrawactionsandsupportformultipleagents  

Theapproachfocusesonprovidinglow-levelaccess torelevantgamestateinformationandactioncapabilities,allowingagents tomake decisionsbasedondetailedenvironmentdata.  

### 🛠️ How toUse  
1. **Installation**: Ensure you have Python installed along with PySC2 dependencies.  
   ```bash
   pip install sc2
   ```
2. **Setup**: Clone the repository and navigate into the directory.  
3. **Usage Example**:  
   - Import necessary modules from `s2env_ modified.py`.  
   ```
   from s2 env_modified import S2EnvModified
   env = S2 EnvModified()
   obs = env.observation_raw()
   print(obs)
   ```
4. **Action Execution**: Use methods like `cmd_raw_ unit()` to issue commands.  
5. **Observation Handling**: Utilize `raw_obs()` to retrieve structured observation data.  

Note: Some features are still under development, suchas handlingmultipleactionrequestsandmulti-agentselection.  

#### 📜 Citation  
No citationprovided