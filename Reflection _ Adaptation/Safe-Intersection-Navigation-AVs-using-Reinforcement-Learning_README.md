<!-- Original Repository Metadata
Repository: Safe-Intersection-Navigation-AVs-using-Reinforcement-Learning
URL: https://github.com/sandeepthalapanane/Safe-Intersection-Navigation-AVs-using-Reinforcement-Learning
Stars: 5
Language: Python
Description: Leveraged Deep Q-Learning to train an autonomous vehicle agent to safely navigate intersections in a SUMO simulation, achieving efficient traffic flow through reinforcement learning.
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Autonomous
Summarized on: 2025-08-02 04:33:05
-->

# Installation (**0 ⌛**)

## 📘 Repository Link  
https:// github.com/sandreepthalapane/Safer-Intersection Navigation-AVs-Using-Reinforce ment-Learning  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems designed to operate independently in dynamic environments  
- **Supporting evidence**: The project focuses on autonomous vehicles navigating intersections using reinforcement learning.  
- Additional relevant categories: Reinforcement Learning, Simulation, Robotics  

## ✍️ Description  
This repository implements a reinforcement learning-based solution for safe intersection navigation by autonomous vehicles (AVs). It uses the SUMO traffic simulation tool to create a virtual environment where AVs learn optimal behaviors through interaction with their surroundings. The project includes training and testing phases for evaluating the performance of the learned policies.

## 🖋️ Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.

## 🔍 Method/ Approach  
The project employs **reinforcement learning (RL)** to train autonomous vehicles to navigate safely at intersections. Key components include:

- **SUMO (Simulation of Urban Mobility)**: Used as the simulation environment to model traffic scenarios.
- **Reinforcement Learning Framework**: A custom RL agent is trained to make decisions (e.g., stop, go, yield) based on observations from the simulated environment.
- Custom Gym Environment: A wrapper around SUMO allows integration with RL libraries like PyTorch or TensorFlow for training.
- Training Process: The agent learns through trial-and-error interactions with the environment, optimizing its policy to minimize collisions and improve safety.
- Testing Phase: Pretrained models are evaluated to assess their ability to navigate intersections under various conditions.

## 💡 How to use  
### 📦 Installation Steps  
1. **Install SUMO**: Follow the official guide [here](https://sumocenter.org/docs/Installation/index.html). Recommended to install on Windows via Conda.
2. **Download and Set Up Conda Environment**:  
   ```bash
   cd <folder_path>/Sumo_Av_Gym
   conda env create --file environment.yaml  
   ```
3. **Activate Environment**: 
   ``` bash
   condactivate sumo Av Gym
   ```

### 🧠 Configuration  
- Modify the `SumO.py` script to set the correct path to the SUMOL binary.
- Adjust the `withGUI` flag in `sumO_env.py`, setting it to `True` for visualization during training or `False` for faster execution.

### 🔄 Training  
- Start fresh training:
  ```bash  
  python train.py  
  ```
- Continue training from a previously saved model:
  ```
  python.train.py --continuetrain --noofepisodes 1600  
  ```

## 🎯 Testing  
- Run the pre-trained model:
   ```  
   python test.py –model 900episode_model.pth  
   ```
- Choose any `.pth` file from the `models` directory for evaluation.

## ⚙️ Citation  
No citation information or academic attribution details were provided in this repository.