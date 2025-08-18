<!-- Original Repository Metadata
Repository: learning_adaptive_safety
URL: https://github.com/luigiberducci/learning_adaptive_safety
Stars: 15
Language: Python
Description: Repository of the work "Learning Adaptive Safety for Multi-agent Systems"
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Multi-Agent
Summarized on: 2025-08-01 16:59:44
-->

# Learning Adapative Safety forMulti-Agent Systems(0 �洙)

## 🌐 Repository Link  
https:// github.com/ luigib erducci / learning_adaptive_ safety  

## 🧩 Category  
**PrimaryCategory: Reflection&Adaptation**  
- Systemscapableofself-reflection.learning,andadaptationovertime  
- ** Evidence**:Foundkeywords:learning,adaptive  
- Additionalrelevantcategories:Multi-Agent  

## ✍️ Description  
Thisprojectfocusesondevelopingadaptive safetymechanismformulti-agent systems throughmachinelearningapproaches. Itincludesimplementationdetails,experimentsetup, andresultsforbothmulti-robotandracingenvironments. Theprojectfeaturesvisualcontentsuchasdiagramsandvideothumbnails toillustratekeyconceptsandexperiments.  

## 💡 PaperSource  
- Preprintavailableat: [arX iv.org/ abs/2 30 9. 10 65 7](https:/ / arxiv.org / abs / 23 09 . 1 06 57)  

## 🔧 Method/ Approach  
Theprojectemploysreinforcementlearningalgorithms suchasPPO, CPO, TD3, andDDPG variants totrainmulti-agentagentswithadaptive safetyconstraints. Theapproachaims toincorporatesafetymechanismsintothelearningprocess,allowingagentstoadapttheirbehaviorbasedonenvironmentalfeedback. Experimentsareconductedinbothmulti-robotandracescenarios,evaluatingdifferentbaselinesandablationstudies.  

Keycomponentsinclude:  
- End-to-endtrainingusingvariousRLalgorithmsonmulti-agentenvironments  
- Ablationsstudytoevaluateimpactofadaptive safetymechanisms  
- Evaluationoftrainedmodelsincontrolledsimulatedenvironments  

## ⚙️ How toUse  
### Installation  
1. Clonenerepo:  
   ``` bash  
   git clone https:// github. com / luig iber ducci / learn ing_ adap tive _ sa fety  
   ```

2. Installdependencies:  
    ``` bash
    pip install --no-cache-dir -r requiremen ts.txt
    ```

### Setup  
AddprojectdirectorytoPYTHONPATH:
``` bash
exportPYTHONPATH=$PYTH ONPATH: $(pwd)
```  

### RunningExperiments  
#### Experiment1 -End-to- EndTraining  
Runmulti- robotenvironment:  
``` bash  
./scripts /run_exp_b aselines.sh[0- 6]
```  
Runracingenvironment:   
``` bash    
./scripts/ run_exp_basel ines.sh[7- 12]
```  

#### Experiment2 -AblationStudy  
Evaluatetrainedmodelswithadaptive safety:  
 ``` bash    
 ./scripts / run_checkp oint_eva l.sh[ 0-2]
 ```  

Resultsaresavedin`logs/baseline s`folder.  

### DockerSupport  
Dockerfileisunderdevelopmentforbetterreproducibility.  

 ## 📖 Citation  
``` bibtex
@misc { berducci 2 02 2,  
      title = { Learning AdaptiveSafety forMulti-Ag entSystems },  
      author = { LuigiBerducciandShuoYangandRahulMangharamandRaduGrosu },  
     year = { 2203 },  
    eprint = {239.06.57},  
    archivePrefix = {arX i v},  
   primaryClass = { cs.R O }  
}  
```