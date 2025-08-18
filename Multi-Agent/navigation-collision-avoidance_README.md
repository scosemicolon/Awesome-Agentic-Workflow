<!-- Original Repository Metadata
Repository: navigation-collision-avoidance
URL: https://github.com/glauberrleite/navigation-collision-avoidance
Stars: 20
Language: Python
Description: Local control techiniques for collision avoidance scenarios on multi-agent system
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous
Summarized on: 2025-08-01 14:33:30
-->

# LocalCollisionAvoidanceTechniquesonMultiAgentRobotNavigationSystems (0⭐)

## 🌐 Repository Link  
https:// github.com/glaberrleitenaavigation-collision avoidance

## 💡 Category  
**PrimaryCategory: Multi-Agent**  
- Multi-Agent systems withmultipleAIentitiesworkingtogether  
- ** Evidence**: Foundkeywords:multi-agent  
- Additionalrelevantcategories:Autonomous  

## 📘 Description  
Thisprojectfocusesonlocalcontrolstrategiesforautonomousrobotsnavigatinginamulti-agentscenario,whereeachrobottriesreachitsgoalasfastaspossiblewhilemaintainingacollision-freepathbasedonlyonotheragents'velocityreadingswithoutanydirectcommunicationbetweenthem. TheimplementationisdesignedforusewithintheROS(Melodic)distributiononUbuntu1804andincludesinstructionsforrunning simulationsusingStageandGazebosimulators.

## 🧾 PaperSource  
No papersourcementioned  

## 🔍 Method/ Approach  
Theprojectimplementsalgorithmsforlocalcollisionavoidanceinmulti-agentrobotnavigationsystems. Itemploysacontrolstrategythatallowseachrobottocomputeitsowntrajectorybasedsolelyonthevelocityinformationofotheragents,eliminatingtheneedfordirectcommunication. TheapproachlikelyutilizesoptimizationalgorithmssuchasOSQP(OperatorSplittingQuadraticProgram)toensurecollisionfreemovements. ThecodeisintegratedwithROS,allowingforreal-timeinteractionwithsimulationsandroboticsystems.

## ✅ How toUse  
1. **InstallDependencies**:  
   - InstallROS MelodiconUbuntu16.0orlater.  
   -(Optional)InstallPython2.  
     - InstallGazebooandStageviaROSpackageinstallation.  
       - InstallOSQPfromsourceifnotalreadyincluded.  

2. **LaunchROSMaster**:  
    `$ roscore`  

3. **RunSimulationwithStage**:  
      - Navigate tothestage_worldsfolder.  
        - Runthesimulationusing:  
          `$ rosrun stageros stagerost <PATH-TOREPOSITORYFOLDER>/stageworlds/world*.world`  

4. **RungazeboSimulation**:  
         - EnsureKobukidriverisinstalledfromthe[yujinroborobot/kobukirepository](https:/ /github.comyujinrobokobuki).  
           - Launchsimulationusing:   
             `$ roslanchmpcorcakobuki_duolaunch`  

## ⚙️ Citation  
No citationprovided