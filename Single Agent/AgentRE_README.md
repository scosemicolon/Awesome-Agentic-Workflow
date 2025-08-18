<!-- Original Repository Metadata
Repository: AgentRE
URL: https://github.com/Lightblues/AgentRE
Stars: 68
Language: Python
Description: Repo for for paper "AgentRE: An Agent-Based Framework for Navigating Complex Information Landscapes in Relation Extraction".
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 05:18:22
-->

# AgentRe (0⭐)

## 🌐 Repository Link  
https:// github.com/Lightsblues /AgentRE  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
Thisrepositorycontainscodefortheacademicpaper"AgentRE:Ancient-basedframeworkfornavigatingcomplexinformationlandscapesinrelationextraction".Theprojectfocusesondevelopinganagent-basedapproachtorelationextractiontasks,whichinvolvesprocessingandanalyzingstructureddatatoextractrelationshipsbetweenentities.  

## 💡 PaperSource  
@in proceedings{shi 2 02 4 agentre,  
author={YuchenShiandGuochaoJiangandTianQiuandDeqingYang},  
title={AgentRE :AnAgentBasedFrameworkFornavigat ingComplexInformationLandscapesInRelationExtraction},  
booktitle={ProceedingsOfThe33r dACMInternationalConferenceOnInformationAndKnowledgeManagement(CIKM'24)},  
year={20 24},  
month={October},  
publisher={ACM},  
address={Boise,ID,USA},  
doi={10 .11 45 /36 27 67 3 .368 79 7 91 },  
isbn={97  9 -8 -40 07 -04 36 -9 /24 /10}  
}  

## 🔧 Method/ Approach  
AgentRE is an agent-based framework designed to navigate complex information landscapes for relation extraction tasks. The approach leverages an autonomous agent that processes and analyzes structured data to identify relationships between entities. Key components include dataset preprocessing, configuration management, and execution via a main script. The framework supports datasets such as SciERC and DuIE2 .0, which are processed using custom utilities.  

The method involves:  
1. **DataPreprocessing**: Custom scripts (`data_pre processor.py`) are used to prepare datasets for training and evaluation.  
2. **ConfigurationSetup**: Users must configure their environment by selecting or creating a config file within the `src /config` directory.  
3. **Execution**: The framework runs through the `main.py` script, allowing users to execute the model with predefined configurations.  

This approach emphasizes modularity and flexibility, enabling researchers to adapt the framework to different datasets and task requirements.  

### 📦 How toUse  
To use AgentRE, follow these steps:  

1. Download the required datasets:  
   - SciERC: [http://nl p.cs.washing ton.edu/sc iIE/](http s://n l p.c s.w ashington.edu/s c iI E /)  
   -- DuIE 2. 0: [https://ai studio.baidu.com /competition/deta il/6 5/ 0/introductio n](https ://a istudio.baidu.co m /competit ion /detail /65 /0 /introduction )  

2. Process the datasets using the utility script:  
```python  
python src/data_utils /data_pre_processor.py  
```  

3. Set up the Python environment:  
Install dependencies using `pip install -r requirements.txt`.  

4. Configure and run the framework:  
- Select or create a configuration file in the `s rc/config` directory.
- Execute the main script:  

```bash  
bash run .sh  
```  
Alternatively, run directly from `main .py`:  
```bash
python src/main.py --config <your_config_file>
```  

### ✅ Citation  
If you use this work, please cite it as follows:  

@in Proceedings{shi_20 _24_agentre,   
author={ Yuchen Shi, Guoch ao Jiang, Tian Q iu, Deqing Ya ng },  
title= {Agent RE: An Ag ent-Based Framew ork for Navi g ating Compl ex Informati on Landscape s in Relati on Ex traction },  
bookti tle={Proceedi ngs Of The 3 3rd AC M Internation al Conferenc e On Inform ation And Knowl edge Manag ement (CI KM '2  4)},   
year={ 2o24 },  
month ={Oct ober},  
publi sher={AC M},  
addres s={Bo ise, I D, US A},  
d oi={1 0. 115 5 / 37 25 6 73 . 38  77 78 9 1 },   
isbn={ 978 -8- 40 o7 - 044 6 - 9 / 23 / 10 }  
}