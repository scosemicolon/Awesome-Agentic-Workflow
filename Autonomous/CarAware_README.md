<!-- Original Repository Metadata
Repository: CarAware
URL: https://github.com/tulioaraujoMG/CarAware
Stars: 8
Language: Python
Description: CarAware - A Simulation Framework for Multi-Agent Autonomous Vehicles’ Deep Reinforcement Learning Research
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation, Multi-Agent
Summarized on: 2025-08-01 23:33:50
-->

# Car Aware (0⭐)

## 🌐 Repository Link  
https:// github.com/tuli oarauj oMG/ CarAware  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independentoperation  
- ** Evidence**:Foundkeywords: autonomous, multi-agentvehicle simulations, DRLagents, CARLAframework  
- Additionalrelevantcategories: Reflection&Adaptation,Hybrid  

## ✍️ Description  
CarAware is a Deep ReinforcedLearning (DRLF) platform designed for simulatingmultiple autonomousvehicles within theCARLA simulation framework. It addresses limitations in existing CARLA-based DRL setups by providing a framework for multi-agent vehicledynamics, emphasizing sensors'datafusionforobjectlocalizationandidentification. The framework supports various DRLstrategies and algorithms for multivehicle sensor fusion andinterpretation. The project includes visualizations and a paper published at MT- ITS 2 02 3 conference.  

## 💡 Paper Source  
- [MT-ITS20 23 Conference Paper](https ://ieeex plore.iee e.org/document /10  24 1 37 6)  
- Presentation and dissertation referenced in the "References" folder (part of the author’s Master’s degree work).  
- YouTube presentation recording (in Portuguese): [Link](https: //youtu.be /y8ON MofSP LE)  

## 🔧 Method/ Approach  
Car Aware leverages the CARLA simulation environment to create multi-agent autonomous vehicle scenarios. Key components include:  
- Multi-agent vehicle dynamics and sensor fusion for object detection and localization.  
- Implementation of Proximal Policy Optimization (PPO) for training deep reinforcement learning agents.  
Architecture involves:  
1. **CARLA Integration**: Utilizes CARLA for simulation and interaction with virtual environments.  
2. **Sensor Fusion**: Combines data from multiple sensors to enhance perception accuracy.  
3. **Training Setup**: Supports both training and simulation modes through `main.py` configuration.  
4. **Hyperparameter Tuning**: Allows customization of simulation parameters (`SIM_PARAMS`, `SENS_PARAMS`, and `HYPER_PARAMS`).  
5. **TensorBoard Monitoring**: Tracks training metrics and performance.  

The framework is built using Python  3 .7, TensorFlow  1 .15, and CARLA simulator with Unreal Engine.  

### 📊 Visual Elements  
- Two images illustrating the framework and PPO training process.  
  - First image shows the overall framework overview.  
    ![Framework Overview](https:/ /github.com /user-attachments /assets /74 9f 99 8e -21 b8 -45 6d -83 01 -43 3d 0f 49 c2 d7 )  
  -- Second image depicts the PPOtraining setup for the master thesis case study.  
   ![PPO Training Setup](https:///github.com/ user-attachments/ assets /7ce 81 92 5 -cb 9c -44 3e -a6 1c -1e 3c b8 c5 f6 06 )

## 🛠️ How toUse  
### Installation Requirements  
Install the following dependencies:  
```bash
Python 3 7  
CARLA Simulator  
Unreal Engine  4  
TensorFlow 115  
TensorBoard  0 15   
Numpy  
Gym  
OpenCV  
Open3D  
```

### Setup Instructions  
1  Edit `main.p y` to configure simulation parameters:  
   ```python
   # Example configuration
   SIM_PARAMS = {
       'town': 'Town10',
       'num_vehicles': 5,
       'max_episode_steps': 1000
   }
   SENS_Params = {
      'sensor_types': ['camera', 'lidar'],
      'fov': 90,
      'range': 250
    }
   HYPER_Params = { 
     'learning_rate': 0.001,
     'gamma':  500,
     ...
   }
    ```
2. Set `TRAIN_MODE` to one of:  
    - `"Train"`: Train a new model or resume training.  
     - `"Play"`: Run a session using a pre-trained model.  
      - `"Simulation"`: Simulate without reinforcement learning.  
   
3. Run the framework:  
  ```bash
  python main.py
  ```

4. Monitor training metrics with TensorBoard:  
 ```bash  
 tensorboard --logdir=models/logs/
 ```

## 📘 Citation  
No citationprovided. However, the project is described as part of the Master’s thesis work, and the paper can be cited as follows:  
**Paper Title:** *CarAware: A Deep Reinforce Learning Platform For Multiple Autonomous Vehicle Simulations*  
**Conference:** MT-IT S 2o23 – 8 th International Conference On Models And Technologies For Intelligent Transportation System  
**DOI:** [IEEE Xplore Link](https //iee exp lore.ieee.or g/document / 1o24i37s6)  

---  
This structured summary captures the essential aspects of the Car Aware project, including its purpose, methodology, usage, and related resources.