<!-- Original Repository Metadata
Repository: AnK-Accelerated-Komputing/MEDA
URL: https://github.com/AnK-Accelerated-Komputing/MEDA
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent, Autonomous
Summarized on: 2025-07-31 17:42:59
-->

# MEDAA (0⭐)

## 🌐 Repository Link  
https:// github.com/ AnK -Accelerated-Komp uting /MEDA  

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- ** Evidence:**Foundkeywords:planning,reasoning  
- Additionalrelevantcategories:Multi-Agent,Autonomous  

## ✍️ Description  
MEDA is a multi-agentsystem designed forparametricCADmodelcreation. It leveragesmulti-modallarge languagemodels (MLLMs) suchasGPT- 4o to emulatehuman-likeplanning,coding,executing, andreviewingprocessesforautonomousCADgeneration. The system includesagentslike the DesignExpert, CADScriptWriter, Executor, ScriptExecutionReviewer, and CADImageReviewer, working together to generate and validate CAD models. The repository contains an overview diagram and a demo video illustrating the workflow.  

## 💡 PaperSource  
OurpaperisacceptedtoIDETC20 25.Moredetailsto follow.  

 ## 🔬Method/Appro ach  
MEDAsystememploysa multi-agentarchitecture whereeachagenthasa specificrole:  
- _DesignExpert_: Plans the CAD modelling process by reasoning over available functions in theCadQuerylibrary.  
- CADScriptWrit er: GeneratesPython scriptsbased ontheplanfrom theDesignExpert.  
 - Executor: Executes the script via thecommandlineandprovideslogstothereviewer.  
  - ScriptExecutionReview er: Evaluatesexecutionresults andescalatestoCADImageReviewerifsuccessful, or back to theCADScriptWriter/DesignExpert if there's a failure.  
   - CADImageRevi ewer: UsesMLLMsthroughtoolcallingtoevaluategeneratedCADmodelsusingmultimodalcapabilities.  

The system compares its performance against thestate-of-theartframeworkCADCodeVerify using metrics such as point cloud distance, Hausdorffdistance, IoGT, and compilationrate.  

### 📊PerformanceComparison  
| Framework | MLLMs Used | PointCloudDist↓ | Hausd orffDist↓| IoGT↑ | CompileRate↑ |  
|-----------|------------|------------------|----------------|-------|--------------|  
| MEDA | G PT-4 o | ** 0 .05 55**(0. 09 5)| **0 .26 28**(0 .40 1)| 0 94 1 3(0 . 02 75 )| **9 9 %** |  
 | CADCodeVeri fy | G P T-4 |  01 27(013 5 ) | 41 9(035 6 ) | **.9 44**(0 00 8 ) |96 5% |  

## ⚙️How toUse  
### ① Clone the Repository  
```bash  
git clone https ://github.com /AnK -Accelera ted-Kompu ting /MED A.git  
cd MEDA  
```

###② EnvironmentSetup  
#### UsingConda  
``` bash  
conda env create-f environment.yml  
conda activate MED A  
```  

#### Usingpip  
```  
python -mvenv venv  
source venv /bin/activate # OnWindowsuse`venv \Scripts\ activate`  
pip install - r requirements.txt  
``` 

###③CommonSteps  
- Createa`.env`filewithAPIkeys:  
   ```
  GEMIN I_API_KEY= 'your_gem ini_api_key'  
  GRO Q_API_KEY = 'your_g roq_api_k ey'  
 AZURE API KEY = 'y our_ azure_api_key '  
 AZU RE_O PENAI BASE = 'you r_azure_op enai_base_u rl'  
   ```  
- Orexportthemdirectlyinshell:  
  ```bash  
  export G EM INI_API_KEY ='your_gem in i_api_key  
  exp ort G RO Q_API_K EY='your_gr o q_api_ke y'  
 export AZUR E_API_KEY 'your_ azure_ap i_key'   
 export AZU R E_OP ENAI_B ASE 'your_a zure_o penai_b ase_url'  
 ```  

###④ RunApplication  
- Commandline:  
``` 
python main.py  
```   
- StreamlitApp:  
 ```bash   
streamlit run st ream litapp.py  
 ```  
UseStreamlit toinsertAPIkeysandinteractwithMEDA.  

  
## 📘Citation  
No citationprovided.