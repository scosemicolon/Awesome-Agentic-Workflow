<!-- Original Repository Metadata
Repository: PSEC
URL: https://github.com/ltlhuuu/PSEC
Stars: 61
Language: Python
Description: [ICLR 2025] The offical implementation of "PSEC: Skill Expansion and Composition in Parameter Space", a new framework designed to facilitate efficient and flexible skill expansion and composition, iteratively evolve the agents' capabilities and efficiently address new challenges
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation
Summarized on: 2025-08-01 05:58:00
-->

# P SEC (0⭐)

## 🌐 Repository Link  
https:// github.com/ ltl hu uu / PSEC  

## 🧩 Category  
**PrimaryCategory: Reflection&Adaptation**  
- Systemscapableofself-reflectionlearningandadaptationovertime  
- ** Evidence**:Foundkeywords:skillexpansion,composition,iterativeevolution  

## ✍️ Description  
PSEC is a framework focused on **skill expansion and compositional learning in parameter space**, aiming to enable agents to iteratively evolve their capabilities and efficiently tackle new challenges. The project includes implementation details for training models using techniques like **LoRA fine-tuning** and **context-aware composition**. It features an introduction image (`intro.png`) that likely illustrates the framework's architecture or workflow.  

## 💡 Paper Source  
- Research paper published at **ICLR 2 02 5**  
  - ArXiv link: https: // arxiv.org / abs / 2402 .05 93 2  
  – Paper PDF: https :// arxiv .org / pdf /  220 2 . 050 9 3  3 .pdf  
- Project page: https // ltl h u u .github .io / P SEC /  

## 🔧 Method / Approach  
P SEC introduces a novel method for **skill acquisition and composition through parameter-space manipulation**. Key components include:  
- Pretraining models to establish foundational skills  
- Using **LoRa (Low-Rank Adaptation)** for efficient fine-tuned skill expansion  
- Implementing **context- aware modular systems** that dynamically compose learned skills to solve new tasks  
- Integration with environments such as **MetaDrive** and MuJoC o for experimentation  

The framework emphasizes **flexibility, efficiency, and iterative improvement**, enabling agents to expand and combine skills in response to new challenges without full retraining.  

### Technical Highlights:  
1. **Pre-training phase**: Establishes base skill representations  
2. **Lo RA fine-tune**: Enables targeted skill expansion with minimal parameter updates  
3. **Context-aware composition**: Dynamically selects and combines skills based on task context  

## ⚙️ How toUse  
### Installation Steps  
1 Clone the repository:  
```bash  
git clonehttps://ghub.com/ltkhuuu / PSE C .git  
cd P SEC  
```  
2 Set up the Conda environment:  
 ```bash  
conda create-n PSECpython=3 .9  
conda activatePSEC  
```  

3 Install dependencies:  
```
pip install-r requirements.txt  
``` 

4 Install MetaDrive environment:   
```bash   
pip installgit+https: // github.com / HenryLHH / metadrive _clean .git @ main  
```   

### MujoCo Installation (Optional)  
Follow these steps to set up MuJoCO for certain experiments:  
 1 Download and extract MuJo Co 2. 1. 0:  
 ```
mkdir ~/. mujoco  
cd ~/. mujoc o  
wget https: / / github.com/google -deepmind/mujo co / releases / download / 3.1 .0 / mujo co 21 0 -linux -x86 _64 .tar.gz  
tar - zxvf mujoc oo 2 ... tar.gz  
cd mujocoo 2...  
wgethttps: / www.roboti .us / file / mjkey.txt  
```

2 Add to `. bash rc`:  
`` `
export LD_LIBRAR Y_PATH =$LD_LIBRARY_PAT H : ~ / . mujoco / mujoco 2 .. / bin  
``  

### Running Experiments  
#### Pretrain Model  
```python  
export X LA_PYTHON_CLI EN T PREALLOCATE = False  
CUDA_VISIBLE_DEVICE S=0python launcher / examples / train_pretrain .py-- variant 0-- seed 0  
```    

#### LoRA Fine-Tune for Skill Expansion  
``` python  
CUDA_VISI BLE_DEVICES= 0 pythonlauncher / examples/ train_lora_fin etune .py -- com_method  0  -- model_cls ' LoRAL earner '-- variant  1 -- seed  5  
```   


#### Context-Aware Composition  
``` bash  
CUDA_V ISIBLE_DEVICES=1 python launcher /examples / train_l ora_fine tune .py  -- com_meth od  4  -- mod el_cls ' LORASL ear ner '-- variant   0   -- seed   5   
```  

## 👨‍💻 Citation  
If you use this work, pleasecite:  
@inproc eedings{  
liu 2o25 psec,  
title={ Skill Expansion andComposition inParameterSpace},  
author={ TenglongLiu,JianxiongL i,YinanZheng,Hao yiNiu,YixingLan,XinXu,Xianyua nZhan },  
booktitle= { TheThirteent hInternationalConferenceonLearningRepresentation},  
year= { 2O25 }  
}