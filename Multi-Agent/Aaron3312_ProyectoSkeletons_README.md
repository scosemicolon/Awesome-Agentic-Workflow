<!-- Original Repository Metadata
Repository: Aaron3312/ProyectoSkeletons
URL: https://github.com/Aaron3312/ProyectoSkeletons
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous
Summarized on: 2025-07-31 16:16:27
-->

# Multi.Agent System withComputer Vision and3DGraphics (0⭐)

## 🌐 Repository Link  
https:// github.com/Aron332/ ProyectoSkeleton

## 💡 Category  
**PrimaryCategory: Multi-Agentsystem**  
- Multi-agentsystems withmultipleAIentitiesworkingtogether  
- ** Evidence**: Foundkeywords:multi-agent,autonomousnavigation,robotagents,objectdetection  
- Additionalrelevantcategories:Autonomous,SystemSimulation,ComputerVision,Unity3D,RealTimeMetrics

## ✍️ Description  
Thisprojectimplementsamulti-agent systemwhere roboticagentsnavigatea3Denvironmenttocollectanddeliverobjects,utilizingcomputervisionforobjectdetectionandautonomoussnavigationcapabilities.TheprojectincludesUnity3Dsimplementationwithrobotprefabs,computervisionusingYOLOv5,anda3Ddashboardforperformanceanalytics. Keyfeaturesincludecollisionavoidance,NavMeshbasednavigation,dynamiclighting,objectmanipulation, andreal-timemetricsvisualization. Theprojectcontainsimages,codefiles,documentation, andavideo demonstrationoftheprojectinaction.

## 📘 Paper Source  
No paper sourcementioned

## 🔧 Method/ Approach  
Theprojectemploysamultilayeredapproachtosimulateanintelligentmulti-agent system:  
1. **Multi-AgentSystem**: Five robot agents collaborate to organize objects between two zones using NavMesh-based navigation and inter-agent communication.  
2. **ComputerVision**: ImplementsYOLO-v5forreal-timeobjectdetectionsfromUDPcamerastreams.  
3. **3DEnvironment**: Built inUnity3Dto simulate adungeon-like environment with dynamic lighting, obstacles, and animated agents.  
4. **PerformanceMetrics**: Tracks real-time metrics such as cubes delivered, total distance traveled, efficiency ratio, and delivery rate.  
5. **Dashboard**: Provides interactive visualization of agent performance through a web-based interface.  

The system integratesUnity3DCoding,Python-basedvisionprocessing, andweb-baseddashboards to create a comprehensive simulation platform.

## ⚙️ How toUse  
1.InstallUnityHubandimporttheUnityprojectfile(`project.unitypackag`)intoUnityEditor.  
   - Navigate to the`codes/ directory` for Unity scripts (`h46.cs`, `robotworld2.cs`).  
2.ConfigureYOLOV5modelinthe`pycodes`directoryforobjectrecognition.  
    - RequiresPython3.x anddependencieslikeOpenCV,Pillow,PyTorch.  
     - Run`CameraController.py`toprocesscamerafeedanddetectobjects.  
      - EnsureUDPstreamisconfiguredcorrectlyforreal-timedetection.  
       - InstallNode.jsandrun`npm install`in`robot-dashboard/src/`todisplaymetrics.  
         - Open`index.html`inbrowserforinteractiveperformancevisualization.  
          - Review`Documentation.pdf`foradditionalsetupinstructions.  

## ⛔ Citation  
No citationprovided