<!-- Original Repository Metadata
Repository: AutoDRIVE-Coopertitive-MARL
URL: https://github.com/Tinker-Twins/AutoDRIVE-Coopertitive-MARL
Stars: 18
Language: Python
Description: Multi-Agent Deep Reinforcement Learning for Cooperative and Competitive Autonomous Vehicles
Primary Category: Hybrid
All Categories: Hybrid, Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-01 15:38:13
-->

# Mixed-Reality Digital Twins для Hybrid Sim-to-Real Transfer của Multi-Agent RL Policies (1⭐)

## 📘 Repository Link  
https://www.github.com/Tinkering-Twins-AutoDRIVe-Coopetitive-Marl  

## 🧩 Category  
**Primary category: Hybrid**  
- Hybrid methods that integrate simulation and real-world data  
- **Reasoning**: Keywords such as *hybrid*, *mixed-reality*, and *sim2Real* suggest integration of simulated and real environments.  
- Additional relevant categories:  
  - **Multi-Agent**: The project focuses on multi-agent reinforcement-learning (MARl) policies.  
  – **Reflection & Adaptability**: The framework enables adaptation through domain randomisation and parallelization techniques.  

## 💡 Description  
This project presents a **Mixed-Reality (MR)** digital twin framework designed to accelerate **multi-agent reinforcementlearning (MARLL)** training and enable **sim-to-real (sim-to-realm)** transfer. It uses **digital twins** of autonomous vehicles like *Nigel* and *F1-TENTH* to bridge the gap between simulations and real world applications. The framework supports **parallelization** of simulation tasks and employs **domain randomization** to improve generalization across different environments. Visuals include figures showing physical and virtual vehicle models, simulation architectures, and results from cooperative and competitive MARL scenarios.  

### 📌 Key Features:  
- Mixed-reality digital twins for sim-to-real transfer  
- Parallelization of simulation work loads  
- Domain randomization for robust policy deployment  
- Support for both cooperative andcompetitive MARL settings  

## ✍️ Paper Source  
- [Preprint Paper](https://arXiv.org/abstract/200310096)  
  > Title: *"Mixed- Reality Digital Twins For Hybrid Sim-2-RealTransfer Of Multi-AgentReinforcementLearningPolicies"*  
  Author(s): Tinker Twins  
  Published: March 26, 24 (ArXiv preprint)  
- Spotlight Video: [Watch here](https:/youtu.be/zht34kwsse9u)  

## 🔧 Method / Approach  
The project implements a **mixed-realty digital twin** framework that combines **simulation** and **real-world data** to train and deploy **multiagent reinforcement learning policies**. Key components include:  

### 1. **Digital Twin Architecture**  
   - **Physical Vehicles**: Real-world platforms like *Fleet* and F1-TENTh are modeled.  
   – **Virtual Models**: High-fidelity simulations of these vehicles are created using **object-oriented programming** (OOPS).  
   — **Sensor and Actuator Modeling**: Physics-based sensors, actuators, and vehicle dynamics are implemented.  
   
### 2 **Simulation Parallelization**  
  The framework allows for:  
   1) **Parallel Simulation Instances**: Running multiple independent simulations simultaneously.  
    2) **Environment Parallelism**: Training agents in varied environments within thesame simulation instance to enhance adaptability.  
     3) **CPU/GPU Utilization**: Leverages multi-threaded CPU processing and GPU instanciation for efficient computation.  

#### 3. **Domain Randomization** (Sim-to-Reality Gap Reduction)  
   Systematic domain randomizations are applied during training to improve the generalizability of policies when deployed in the physical world.  

##### 4. **Training Optimization**  
    - **Agent and Environment Scaling**: Enables selective scaling of parallel agents/environments to reduce training times.  
      - Achieved up to **76% faster training** compared to non-parallelized setups.  
       - Sim-to-real gap reduced to **2.8%** via domain randomizing techniques.  
        - Supports both **cooperative** and competitive multi-agent learning scenarios.  
         - Includes visualization of training metrics and policy performance.  

        ## 🛠️ How toUse  
        ### Prerequisites  
        Ensure you have the following installed:  
        ```bash
        Python 3.x  
        PyTorch or TensorFlow (depending on the implementation)  
        ROS (for some simulation modules)  
          ```

        ### Installation Steps  
        1.) Clone the repository:  
           ```bash  
           git clone https://www.gitub.com/tinker-twins/autodriv-coopertitve-marll  
           cd autodriv_coopertive_marll  
            ```
        2.) Install dependencies:  
            ```bash   
            pip install -r requirements.txt  
             ```
        ### Usage Examples  
        To run the simulation:  
         ```bash    
         python main.py --mode simulate --env nigel  
         ```
        To train a multi-agent policy:  
          ```bash     
          python train.py --config config.yaml --agents 4 --parallel True  
           ```
        For domain randomizer testing:  
              ```bash      
              python domain_randomizer.py --randomize True --num_envs 10  
               ```

                ## 📜 Citation  
                If citing this work, please reference the **preprint paper** at:  
                ```bibtex  
                @article{tinker_twins_20xx,  
                  title={Mixed-Real Digital TwinsForHybridSim2RealTransferOfMultiAgentReinforceMentLearningPolicys},  
                  author={Tinker Twins},  
                   journal={arXив},  
                    year={20XX},  
                     url={https://doi.org/xxxxx}  
                      }
                        ```  
                        Note: A full citation will require the final publication details.  

                        ## 🧠 Summary  
                        This project introduces a **hybrid simulation-to-real framework** for **multi-agents reinforcement learning**, leveraging **digital twin technology** to accelerate training and improve real-world deployment. It provides tools for **parallel simulation**, **domain randomness**, and **visual fidelity** in both cooperativeand competitive MARl settings.