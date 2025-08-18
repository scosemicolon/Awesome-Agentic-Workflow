<!-- Original Repository Metadata
Repository: AppAgent
URL: https://github.com/TencentQQGYLab/AppAgent
Stars: 6049
Language: Python
Description: AppAgent: Multimodal Agents as Smartphone Users, an LLM-based multimodal agent framework designed to operate smartphone apps.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 19:13:47
-->

# [ChI 0205]AppAgent (1⭐)

## 🌐 Repository Link  
https:// github.com/TencenQQGY Lab/AppAgent  

## 🧩 Category  
**PrimaryCategory:Single Agent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## 💡 Description  
AppAgent is a novelLLM-basedmultimodalagentframeworkdesignedtooperate智能手机applicationsbymimickinghumanlikeinteractions,suchastappingandswiping.Theprojectincludesdemo videos,demostratingtheagent'sabilitytoperformtaskslikefollowingauseronX(Twitter)andpassingCAPTCHA.ItalsofeaturesanoptionalgridoverlayforlocatingUIelementsandsupportsmultimodalmodelslikegpt4visionpreviewandqwenvlmax.  

## ✅ Paper Source  
- [ArXiv Paper](https:/ /arxiv. org/abs /23 12 .13 77 1) - "AppAgent: A Multimodal Agent Framework for Smartphone Applications"  

## 🔍 Method/ Approach  
AppAg ent uses a simplifiedaction spaceto interactwithsmartphoneapps,allowingtheagentto performtasks like tapping andswiping without requiring system backendaccess. It employs two main learning methods:  
1. Autonomousexploration: Theagentlearnsbyexploringnewapps onitsown.  
2. Human demonstration: The agentobservesandreplicateshumaninteractions.  
The framework includes a knowledgebase generatedfrom these processes, enabling the agentto executecomplex tasksacrossdifferentapplications. Additionally, it supports a gridoverlay feature for locating unlabeled UI elements.  

The system integrates multimodal models such as gpt- 4-v vision preview and qwen-v l max for enhanced perception and decision-making capabilities.  

 ## 🚁 How toUse  
### 🛠️ Step1.Prerequisites  
1.Download andinstall[ADB(AndroidDebugBridge)]( https:// developer.android.com /tools /adb ) on your PC.  
3.EnableUSBdebugging on your AndroiddeviceviaDeveloperOptions.  

### 📱 Step2.Setup  
Connect your Android devicetoyourPCusingUSB. EnsureADBis properly configured.  

#### 🧾 Step3.InstallDependencies  
Install required libraries and frameworks, including support for the chosen multimodal model (e.g., gpt4-vl or qwen vl max).  

#### 👨‍💻 Step4.RunAppAgent  
Execute the script to launch the agent and specify the task to be performed on the Android application.  

Example command:  
```bash
python run_agent.py --model gpt_4_vision_preview --task follow_user_on_twitter
```

## 📘 Citation  
To cite thiswork,use the following BibTeX entry:  
```
@article{zhang20 23,
title={AppAgent:A Multimod al Agent FrameworkforSmartphoneApplications},
author={Zhang, Chi and Yang, Zhao and Liu, Jiax uan and Han,Yucheng and Chen,Xin and Huang,Zebiao and Fu,Bin and Yu,Gang},
journal={arXiv preprint arX iv:230 1 2. 14 7 71 },
year={200 3}
}
```