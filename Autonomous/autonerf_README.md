<!-- Original Repository Metadata
Repository: autonerf
URL: https://github.com/PierreMarza/autonerf
Stars: 19
Language: Python
Description: Code for IROS 2024 paper "AutoNeRF: Training Implicit Scene Representations with Autonomous Agents"
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 14:38:56
-->

# AutoNeoRf: TrainingImplicitSceneRepresentationswithAutonomousAgents (0⭐)

## 🌐 Repository Link  
https:// github.com/Pierremaz/autonorf

### 🏵️ Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomoussystemscapableofindependentoperation  
- ** Evidence**:Foundkeywords:autonomous  
- Additionalrelevantcategories:Planning&Reasoning  

## 📘 Description  
AutoNeRf is a PyTorch implementation of a research paper that explores training implicit scene representations using autonomous agents. The project integrates three major components: a policy module for autonomous navigation, a semantic NeRF for scene reconstruction, and Nerfstudio for high-quality neural radiance field rendering. It includes detailed setup instructions, data preparation steps, and links to pre-trained models and datasets. The repository also features a graphical abstract illustrating the overall framework.

## 🧾 Paper Source  
- [AutoNeRG: Training Implicitscene Representationswith Autonomous Agents] (https:/ /arxiv. org/abs /23 04 .11 24 1)  
- Original paper reference: [AutoNerf:TrainingImplicitScene RepresentationsWithAutonomousAgens] ( https:/ / arxiv. or g/ abs /21 07 .06 01  1 )  

## 🔍 Method/ Approach  
AutoNef combines autonomous agent behavior with neural scene representation learning. The method involves:  
1. **Policy Module**: Used for data collection during NeRFtraining by autonomously navigating environments. Based on Object-Goal Navigation frameworks.  
2. **Semantic NeRf**: A variant of Neural Radiance Fields that incorporates semantic information for more meaningful scene reconstructions.  
3. **Nerfstudio**: Utilized for high-fidelity scene rendering and visualization.  
The integration allows autonomous agents to gather data, which is then used to train implicit scene models, enabling better reasoning and planning capabilities in complex environments.

## 💡 How toUse  
### Setup Instructions  
1) **Policy Component**  
   - Use Docker/Singularity image:  
     ```
     cd policy  
     singularity pulldocker:// devendr achaplot /habitat:sem _exp  
     ```  
   Run scripts via `policy/exec_run .sh`.  

2) **Semantic_Nerf**  
Install dependencies:  
```bash
cd semantic_nerf  
conda create--name semantic_ nerf python =3. 7  
conda activate seman tic_ ner f  
pip install--upgrade pip setuptool s  
pip instal l-r requir ements.txt  
```  

3) **N erfstudio**  
Ensure CUDA compatibility and install:  
```
conda create—name nerf studio -y pyth on=3 .9  
conda activ ate nerf st udi o  
pip inst al l torch ==1. 12 .1 +cu1 6 torchvision ==0.  3. +cu 16 — extra -index-url https ://download .pytor ch.org /whl /cu16  
pip ins tall git +https ://github.com /NV labs /tiny -cuda -nn /#subdirectory =bind ing s/tor ch  
pip in stall -e .  
ns -install -cli  
pip i nstall scikit -f mm # Required for planning benchmarks  
```  
### Data Preparation  
- Download and unzip datasets into respective folders (`policy`, `semantic_ner f`, `nerf studio`).  
- Pre-trained models for Mask- RCNN and modular policies are available for direct use.  

## ✅ Citation  
Cite the paper as follows:  
- AutoNeR f: TrainingImp licitSceneRepresent ations withAutonomous Agents (https: //arxiv .org /abs / 23.04 /11 .24 . 1 )

For the original paper referenced in the project:  
AutoNERF: Trainingimplicit scenerepresentations with autonomous agents (https :/ /arx iv.org /abs/ 21.07 /06.01 .1 )