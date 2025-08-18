<!-- Original Repository Metadata
Repository: marl-experiments
URL: https://github.com/HIRO-group/marl-experiments
Stars: 9
Language: Python
Description: Repository for conducting RL experiments on multi-agent systems
Primary Category: Autonomous
All Categories: Autonomous, Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-01 22:34:53
-->

# Description () ⭐

## �ink Repository Link  
https:// github.com/HYRO-group/marlexperiments

##

**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independent operation  
- **Additionrelevant categories**:Reflection & Adaptivation,Multi-Agent

##

## 📘 Description  
This repository serves as a platform for conducting experiments in multi-agent reinforcelearning (MARL). It provides a framework for running simulations and evaluating different MARL algorithms within various environments, particularly focusing on traffic scenarios using theSUMO simulator. The project supports both standardPettingZoonvironments and custom setups, allowing researchers to configure and execute experiments with ease.

## 🖋️ Paper Source  
No paper sourcementioned

##

### 🔬Method/Approache  
The project leveragesmulti-agent reinforcementlearning techniques to train agents in simulated environments. Key components include:  
- Utilization of thePetting Zoo library for environment interaction.  
- Integration withSUMO (Simulation of Urban Mobility) for traffic simulation tasks.  
The repository includes implementations of various MARL algorthms, such as actor-critics and DQN (Deep Q-Network), with configurations tailored for specific environments. The focus is on enabling experimentation with different reward structures and hyperparameters to optimize agent performance in complex, dynamic settings.

## ✅ How toUse  
To get started, follow these steps:  
1. **Install Dependencies**:  
   - Python  3.x (specifically tested with 3.xx)  
   Conda (tested with version 2xx)  

2. **Create Conda Environment**:  
```bash
conda env create-f environment.yml  
```
3. **Setup SUMO (Optional)**:  
For SUMO-based experiments:  
``` bash
sudo add- apt-repositoryppa:sumostable  
sudo apt-getupdate  
sudo appt-get installsumosumo-tools sumodoc  

echo 'exportSUMO HOME="/usr/sharesumo"' >> ~ /.bashrc  
source ~ /. bashrc  
```

4. **Activate Environment**:   
```bash  
conda activate marlexp  
````

5. **Instal Package**:  
`````bash 
pip install - e .  
``

6. **Run Experiments**:  
Use configuration files to define and run experiments:   
``` bash  
python ac-independent-SUMOp.py - c experiments/ sumo4x 4-dq n-independent.config  
``  
Or for parameter-sharing variants:  
`` ```bash  
python dqn-independent-ps.py-c experiments/ suma-2 x2-ac-independen t-ps.config  
```  

7. **View Results**:  
Results are stored in CSV files under the `runs/` directory, and can be analyzed using TensorBoard:  
`tensorboard -- logdir runs/`

## 🧾 Citation  
No citationprovided