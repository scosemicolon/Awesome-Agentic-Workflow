<!-- Original Repository Metadata
Repository: ManiSkill-Learn
URL: https://github.com/haosulab/ManiSkill-Learn
Stars: 66
Language: Python
Description: ManiSkill-Learn is a framework for training agents on SAPIEN Open-Source Manipulation Skill Challenge (ManiSkill Challenge), a physics-rich manipulation skill benchmark with large-scale demonstrations. 
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Planning & Reasoning
Summarized on: 2025-08-01 05:33:11
-->

# ManيSkill-Learned (0⭐)

## 🌐 Repository Link  
https:// github.com/ haosu lab/ Mani Skill-Learn  

## 🧩 Category  
**PrimaryCategory: Reflection&Adaptation**  
- Systemscapableofself-reflectionandadaptationovertime  
- ** Evidence:**Foundkeywords: learning, adaptation, policy learning  
- Additionalrelevantcategories: Planning&Reasoning  

## ✍️ Description  
Mani Skill Learn is a learning framework designed for trainingagentsonthe SAPIENOpen-SourceManipulationSkillChallenge, a physics- rich generalizablemanipulationskillbenchmarkoverdiverseobjects with largescaledemonstrat ions. The framework supportsvisualinputs, particularlypoint-cloudinputs, whicharewidelyaccessibleinreal-worldsettingslike self-drivingandrobotics. Itimplementsvariouspointcloud-basednetworkarchitectur es(e.g.,PointNet,PointNetTransformer) adaptedtolear ning-from-demos algorithms(e.g.BehaviorCloning( BC ),Offline/BatchRL(BCQ,CQL,TD3-B C )). Userscan easilydesignnewnetworks,newalgorithms,changeobservationprocessingframeworks, andgeneratecustomdemon strations.

## 📘 Paper Source  
- [ArXiv link for point cloud use in reinforcement learning](https:/ /arxiv. org/pdf/ 18 12 .07 17 9.pdf )  
-  [BCQ paper](https: //arxiv .org /pdf /180 2. 02 89 3.pdf ) (not directly referenced but related to offline RL)  
-   [CQ L paper]( https: // arxiv . org / pdf / 2 00 6 .04 77  9 .pdf )  
  -  [TD 3- BC paper]( http s: // a rx iv .or g / p df /  21 06 . 0  68 60 .p d f )

## 🔧 Method/ Approach  
The framework focuses on **learning-from-demostrations(LfD)** techniques, enabling agents to learn manipulation skills through demonstrated behaviors. Key components include:  
- Support for **point cloud inputs**, crucial for real-world applications like robotics and autonomous systems.  
- Integration of multiple **LfD algorithms**: Behavior Cloni ng (BC), BCQ, CQL, and TD3- B C.  
  These algorithms leverage large-scale demonstration datasets to train policies efficiently.  
 - Implementation of **point-cloud-based neural networks** such as PointNet and PointNet Transformers.  
   - Modular design allows users to customize network architectures, observation processing pipelines, and learning algorithms.  
     - Includes tools for **replay buffer management**, **trajectory saving**, and **dataset chunking** for scalable training.  
       - Bug fixes and updates ensure robustness in environment interactions, especially in complex tasks like robotic segmentation.

## 💡 How toUse  
### Installation  
```bash
pip install -r requirements.txt
```

### Simple Workflow  
#### Download Data -QuickExample  
``` bash
python download_data.py --task pushchair
```
#### Evaluation on SimplePretrainedModels  
``` python
python evaluate.py --model_path pretrained_model.pth --task movebucket
```)
#### Train a SimpleAgentwithBehaviorCloning ( BC )  
```python
python train_bc.py --config configs/bc.yaml
```)  

### FullTrainingandEvaluationPipeline  
```shell
python run_pipeline.py --mode train --config full_config.yaml
```  

### Submit aModel  
``` shell
python submit_model.py --checkpoint_path model.pth --competition_id maniskill_challenge
``

## ✅ Citation  
No citationprovided.  

## 🔒 License  
No licenseinformationmentioned.