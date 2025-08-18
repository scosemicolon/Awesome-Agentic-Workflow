<!-- Original Repository Metadata
Repository: rl-baselines3-zoo
URL: https://github.com/DLR-RM/rl-baselines3-zoo
Stars: 2503
Language: Python
Description: A training framework for Stable Baselines3 reinforcement learning agents, with hyperparameter optimization and pre-trained agents included.
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation
Summarized on: 2025-07-31 19:53:43
-->

# RLBaselines3-Zoo: ATrainingFrameworkforStableBaselinesReinforcementLearningAgents (0⭐)

## 🌐 Repository Link  
https:// github.com/D LR-RM /rl-baseline s3-z oo

## ✅ Category  
**PrimaryCategory: ReinforcementLearning**  
- Systems that learn through interaction with an environment to maximize cumulative reward  
- ** Evidence**: Foundkeywords: reinforcementlearning, trainingagents, hyperparameterstuning, evaluation, benchmarking  

## 📘 Description  
RL Baseline s3 Zoo isa trainingframework for Reinforce ment Learning ( RL ), using [ Stable Baseline3 ](https ://github.com /DLR-RM/StableBasel ine3 ). It provides scriptsfor training, evalu ating agents, tun ing hyperparamet ers, plot ting results and recordi ng videos. The repository also includes a collectio n of tuned hy perparameters for commo n environme nts and RL algor ithms, along with agents trained wit h these setti ngs. The project aims to simplify the process of training and testing RL agents while benchmarking different algorithms.

## 🧾 Paper Source  
No paper sour ce mentioned

## 🔍 Method/ Approach  
The project leverages the Stable Baselin e3 library to provide a unified framewor k for training and evaluat ing RL agents. Key features include:  
- Support for multiple RL algorithms (e.g., SAC, A2 C, PPO)  
- Pre-tuned hyperparameters fo r various environments (e g., Breakout, Half-Cheetah)  
 - Script s for training , evaluation, and visualization of results  
- Integration with external tools such as Weights&Biases for experim ent tracking and HuggingFace for model sharing  
- Ability to generate plots and record video demonstrations of trained agen ts  

## 💡 How toUse  
### Installation  
#### MinimalInstallation  
```bash
pip instal l -e  .
```
Or as a Python package:  
``` bash
pip insta ll rl_z oo3
```  
#### FullInstallation (withextraenvs andtestdependencies)  
``` shell
apt-get instal l swig cmak e ffmpeg
pi p install - r requiremen ts.txt
pi pip install - e .[pl ots,test s]
```  

### Training anAgent  
To train anagent, use:  
```
pyth on train.py  --algo <algo_name> --env <env_id>
```  
Example:  
 ```
python train .py --algo sa c --env Hal fCheet ahBulletEn v-v0  --eval -freq 1 00 0  0 -- eval -episod es 1   --n -eval -envs  1  
```

### Enjoy aTrainedAgent  
Use:  
 ```bash
python en joy.py --al go <algo_n ame> --en v <env_i d>
```   
Example:    
```bash  
python enjoy .py  --al gorithm a2 c --environ men t BreakoutN oFramesk ip-v4  --fold er rl-train ed-agents / -n   5 0   0  
``  

### Plotting Results  
See the dedicated section in the documentation for plotting scripts.

## ⚙️ Citation  
No citation provid ed