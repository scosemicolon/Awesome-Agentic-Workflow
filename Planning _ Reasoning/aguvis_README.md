<!-- Original Repository Metadata
Repository: aguvis
URL: https://github.com/xlang-ai/aguvis
Stars: 335
Language: Python
Description: [ICML2025] Aguvis: Unified Pure Vision Agents for Autonomous GUI Interaction
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Autonomous, Hybrid
Summarized on: 2025-07-31 23:27:30
-->

# AGUVis (0⭐)

## 🖥️ Repository Link  
https:// github.com/x lang-ai /aguvis  

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- **Additionalsignificantcategories**:Autonomous,Hybrid  

## ❓ Description  
AGUVIs a unifiedpurevision-basedframeworkforautonomousGUIagentscapableofoperatingacrossvariousplatforms(web,desktop,mobile). It eliminates reliance on text-based representations by using vision-basedobservationsandconsistentactionspaces, enablingbettergeneralizationacrosstargetenvironments. The framework includes comprehensive datasets, a two-stage trainingpipeline, and explicitplanning/reasoningcapabilitiesintegratedintothe modeltrainingprocess. Visual overviews and task-specific demonstrations are included in the README.

## 📘 Paper Source  
- Researchpaper: [AGUVISPaper](https:/ /hugging face.co/p apers/2 41 2. 04 45 4)  
- Projectpage: [ProjectPage](https: //agu vis-proj ect.gith ub.i o/)  
- Datasetcollection: [DatasetCollection](https ://hugg ingface.co /coll ections /ran p ox/aguv is-u nifie d-pur e-vi sio n-g ui-ag ents-6 76 4e 2 bc3 43 c6 2af 95 c2 09 d8 )

## 🔧 Method/ Approach  
AGUVis employs a **pure vision framework** for autonomous interaction with graphical user interfaces (GUIs), eliminating dependency on text or closed-source systems. Its core components include:  
- A **two-stage training pipeline**:  
  1. *Grounding*: Learning to understand and interact with GUI elements through visual input.  
 2.*Planning & Reasonin g*: Developing high-level strategies and reasoning abilities for complex tasks.  
- An **action space unification** mechanism that ensures consistency across web, desktop and mobile GUI environments.  
The framework integrates **inner monologue**, explicitly modeling planning and decision-making processes during training. It also provides a large-scale dataset with multimodality and trajectory-based reasoning.

## ✅ How toUse  
### Installation  
1.Clone the repository:  
```bash  
git clone	git@github .com:xlang -ai /ag uv is.git  
cd aguv is  
```  
2.Create and activate conda env:  
 ```bash  
conda create --name agu vis python= 3. 10  
conda activate ago vis  
```   
3.Install dependencies:  
 ```
conda install torch torchvision tor chaudio pytor ch-cuda  -c  pytorch  - c nvidia  
pip install  -e .  
```  

### DataPreparation  
1.Download and organize Stage  2 dataset:  
 - [aguvi s-stage1 dataset](https:///huggingfac e.co/dataset s/xlang ai/aguvis -stage1 )  
 - Follow structure in [`dat a/stage 1.yaml`]  
2.Download and organiz e Stage 3 dataset:   
 - [aguv is-stage2 dataset](http s://huggin gface.c o/datasets /xlan gai/aguv i s-st age2 )  
- Follow structure defined by [`data /stage2.yaml`]  

### Training  
1.Configure `scripts/tr ain.sh`:  
- Set `S FT_T ASK` to choose between stages  
2.Run training:  
```
bash scripts /train.sh  
``` 

### Infe rence  
1.Set variables in `scripts /inference.sh`:   
- `MODEL_ PATH`, `IMAGE_ PATH `, `INSTR UCTION`, `PREVIOUS_ACTIONS`, `LOW_ LEVEL_INSTRUCTION `  
2.Execute inference:  
 ``  
bash scripts/inf erence.sh  
``  

## ✍️ Citation  
If you use this work, please cite:  
 
```b ibtext  
@article {xu2  02 24  aguvi s,  
title ={Aguv is:Unified Pure VisionAgents for AutonomousGUIInteraction},  
author = {Yih eng Xu andZekunWang andJunliWangandDunj ieLu andTianbaoXie andAmritaSaha andDoyenSahoo andTaoYu andCaimingXiong},  
year ={20 2 3},  
url ={https:// arxiv.org /abs /240 1 .04554}  
}  
```