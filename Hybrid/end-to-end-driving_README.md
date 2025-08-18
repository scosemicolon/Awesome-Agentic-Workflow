<!-- Original Repository Metadata
Repository: end-to-end-driving
URL: https://github.com/oskarnatan/end-to-end-driving
Stars: 23
Language: Python
Description: Implementation code for: End-to-end Autonomous Driving with Semantic Depth Cloud Mapping and Multi-agent, IEEE Trans. Intelligent Vehicles, 2022.
Primary Category: Hybrid
All Categories: Hybrid, Autonomous, Multi-Agent
Summarized on: 2025-08-01 13:24:24
-->

# End.to-end AutonomousDriving with SemanticDepthCloudMapping and Multi-Agent (0⭐)

## 🌐 Repository Link  
https:// github.com/oskar natan/end- to-end-driving  

## 🧩 Category  
**PrimaryCategory: Hybrid**  
- Hybridapproachescombiningmultiplemethodologiesortechnologies  
- ** Evidence**:Foundkeywords: integrated,fusion  
- Additionalrelevantcategories:Autonomous,Mult i-Agent  

## ✍️ Description  
Thisprojectfocusesonend-to-endautonomousdrivingusingsemanticdepthcloudmappingandmulti-agenttechniques. Itintegratesperceptionandcontrolsystemsformobilerobotsinreal-worldenvironments,withanemphasisonfusionofmultisensorsanddeeplearningmodels. Theprojectincludesimplementationsofdifferentmodelsvaryingfromsemanticsegmentationtofusion-basedapproaches,alongwithinstructionsfortraining,evaluation,anddatasetgeneration.

## 📘 PaperSource  
- O. Natana ndJ. Miur a,“End-to-EndAutonomousDrivingwithSemanticDepthCloud MappingandMulti-Agent,”IEEETrans.IntelligentVehicles,20 22.[[paper]] (https:// doi.org/ 10 .11 09 / TIV .201 2 .3118 53 03 )  
- Otherrelatedworks:  
  - O. Na tan andJ. Miu ra,“DeepIPC:D eeplyIntegratedPerceptionandControlforMobileRobotinRealEnvironments,”arXiv :22 07 .09 93 4 ,203 2.[ [pap er ]](https :// arx iv .org / abs / 2 27 . 0 99 34 )  
  – O. Nan andJ.Miura,“TowardsCompactAutonomousDriv ingPerceptionwithBalancedLearningandMultisensorFusion,”IEEE Trans.IntelligentTransportationSystems,2  2. [ [p ap er ] ](https : // doi .org/  1  0 . 11   0 / TITS .2 31   . 3 14 9  37 0 ) [ [c o d e ] ] (https : / / g ith ub .com / os k arn at an / c om pa ct - p er ce pt ion )  
– O. Nam andJ .M i u r a , " Sem anticSegmentationandDepthEstimationwithRG B andDVS SensorFusionforMulti-viewDrivingPerception," inProc.A sianConf.PatternRecognition(ACPR ),JejuIsland,SouthKorea,Nov.2 1,pp.35 2– 36 5. [  [p a p e r ] ]  (https: // doi.org / 1   / 97 8 - 3 - 0   3   1 -  5  4  7  9 - 26 )

## 🔧 Method/ Approach  
Theprojectemploysa hybridapproachthatcombinesdeep learningwithsensorfusiontechniquesforautonomous driving. Keycomponentsinclude:  
- Semantic segmentation and depth estimation using RGB and Dynamic Vision Sensor (DVS) fusion.  
- Integration of perception and control systems through deep neural networks.  
  This allows for real-time decision-making and navigation in dynamic environments.  
Thearchitectureutilizesmulti-agentframeworksforcoordinatingdifferentmodules,suchas perception, planning, and control.  
It also incorporates existing frameworks like TransFuser for semantic depth cloud mapping.  
Multiple models are implemented, including X13 (propos ed model), S13, CILRS, AIM, LF, GF, and TF, each varying in complexity and sensor integration.

## 💡 How toUse  
### Prerequisites  
- Linux operating system  
- Python 3  
- NVIDIA CUDAToolkit  
- PyT orchGPU  
- UnrealEngine4 (UE4)  
- CARLA simulator (version 0. 9. 1. 0)  

### InstallationSteps  
1. **Install Unreal Engine4:**  
   Follow the official documentation: https: // docs.unreal engine.com / 4.  8 / en - US / SharingAndRe leasing / Linux / BeginnerLinuxDeveloper / SettingUpAnU nrealWorkflow /  

2. **Instal l CARLA:**  
  DownloadCARLA 0.x.x from: https:/ / github.com / carla -simulator / car la / releases / tag / 0.xx.x  
  Extract to a direc tory (e .g., ~/ OS KAR / CAR LA / CARLA _xx.x.x ).  

3. **Setup Environment Variables:**  
```bash
export CUDA_VISIBLE_DEVICES=0
```

### DatasetGeneration  
1.Download the dataset or generate it using CARLA:  
``` bash
CUDA_VISIBLE_DEVICES =0 ./ leaderboard / scripts / run_expert .sh
```
Results will be saved in the `data` subfolder.  

### Model Training & Evaluation  
1.Navigate to respective model folders:  
   - x13  
   – s13   
   – cilrs  
   — aim  
   --- late_fusion  
   ---- geometric_fusion   
   ----- transfuser  

2.Follow instructions in each folder's README.md for training, validation, and testing.  

3.Use pretrained models from:  
[Google Drive Folder](https: / / drive .google.com / drive / folders /  6 mplOXg YX ov w_H b ri Q9 50 N5 YG6 v z ibi ? us p = sharing )

### AutomatedDrivingEvaluation  
1.Run CARLA Server:  
 ```bash
CUDA_VISI BLE_DEVICES= 0 ~/ OSKAR / CA RLA / CARL A_0 .9 .1  .1 / CarlaUE4 .sh - opengl -- world - port = 210 0  
```

2.Run Expert to Generate Data:  
 ```
CUDA_VISIBLE_DEVICE S=0./ leaderbo ard / scri pts / ru n_expert. sh
 ```

3.Run Agents for Automated Driving:  
```
CUDA_VISIBLE_DEV ICES=0 . / leade rb oard / scrip ts / ru nevaluation .sh  
````

## ⚙️ Citation  
No citationprovided. However, the project references several academic papers and codebases, which should be cited accordingly. Users are encouraged to reference the original papers listed in the "Related Works" section.