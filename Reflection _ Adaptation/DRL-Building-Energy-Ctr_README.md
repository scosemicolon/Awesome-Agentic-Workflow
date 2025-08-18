<!-- Original Repository Metadata
Repository: DRL-Building-Energy-Ctr
URL: https://github.com/ULudo/DRL-Building-Energy-Ctr
Stars: 23
Language: Python
Description: Harness the power of deep reinforcement learning to optimize your Home Energy Management System (HEMS). Our tailored agent, trained on the CoSES ProHMo Modelica framework, efficiently controls a building's heat pump and thermal storage valve.
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation
Summarized on: 2025-08-01 13:21:31
-->

# DRI-Buildings-Energy-Control (0 stars)

## 🌐 Repository Link  
https://www.github.com/uludo/drl-building-energy-ctr

## 🔍 Category  
**Primary category: Reinforcement learning applications in energy systems**  
- **Subcategories:** Energy management systems, deep reinforcement learning (DRL), home energy management systems (HEMs)  
- Evidence: The project focuses on applying deep reinforcement-learning techniques to control building energy systems, particularly through the optimization of heating and cooling processes.

## 📘 Description  
This repository contains the source codes for a Deep Reinforcement-Learning (D RL) agent designed for HomeEnergyManagementSystems (HEM S). The goal is to manage the operation of a building’s heat pump system and a thermal storag e system via a three -way valve. The agent uses a custom-built Gym environment that simulates the building dynamics based on a model derived from the CoSE S ProH Mo Modelica framewor k. The main objectives are to maintain thermal comfort within defined constraints while minimizing electricity consumption.

## ✅ Paper Source  
- [IEEE Xplo re Publication](https:/ /ieeexplo re.ieee.or g/do cument/1 02 0 28 44)  
  - Title: *RecurrentSoftActorCriticReinforcementLearningforDemandResponseProblems*  
  – Authors: Ludolfinger et al.  
  — Conference:  2  0   2   3   I E E E   B e l g r a d e   P o w e r T e c h  
  -- DOI: 10 .11  1  /P o w erT ec h55 4 46 .2 3  /1 2    0     2      8       4       2  

## 🧠 Method/ Approach  
The project employs a **Recurrent SAC (RSAC)** algorithm, which is a variant of the Soft Actor-Critic (SAC) method extended to handle sequential decision-making tasks. This allows the agent to learn temporal dependencies in the environment, making it suitable for managing dynamic energy systems like buildings. 

Key components include:
- A **Gym-based simulation environment** built upon the CoS ES ProHMO Modelica model.
- Training of the agent using **PyTorch**, with support for both PyTorch and TensorFlow backends.
- Optimization of the energy system by balancing two objectives: maintaining thermal comfort and reducing electricity costs.

## 💡 How to use  
### Installation  
To get started, install the required Python packages:

```bash
pip install tor ch numpy pandas gy mnasium p yfmi ten s or flow
```
### Running the Code  
Train the reinforcement learning policy using the following command:

``` bash
python ./ src /train_rsac .py
````

### Dependencies  
Ensure that all dependencies are properly installed, including the `pyfmi` library for interfacing with the Modelica-based simulation models.

## ⚙️ Citation  
If you utilize this code for research purposes, please cite the associated publication as follows:

``` bibtex  
@ INPROCEEDING {10  30 84  4 ,  
  author = {Ludolfin ger, Ulr ich and Z insm eist er, Dan iel and Pe ric, V ed ran S. an d Ham ac her, Th omas and H au ke, Sa scha and Ma rte ns, Ma ren },  
  bookt itle = {20 3 IEEE Be lg ra de Po wer Tech },  
   t it le = {Recu rrent So ft Ac tor Cri tic Re info rcem ent Le arning fo r De mand R espon se Pr oble ms },  
    ye ar = { 23 },  
     pa ge s = {1 -6 },  
      do i = { http :// dx.doi.org /10 /11 /Po we r Tec h5 54 6 /2 2 /12  /28 /44 }  
}  
```