<!-- Original Repository Metadata
Repository: Self-Driving-Car-CARLA
URL: https://github.com/rudrajit1729/Self-Driving-Car-CARLA
Stars: 17
Language: Python
Description:  Autonomous driving agent in CARLA Simulator trained using reinforcement learning
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Autonomous
Summarized on: 2025-08-01 16:16:16
-->

# Self Driving Car - CARLA (1 ⭐)  
**Note:** The repository has 0 stars as of the last update.  

## 🔖 Repository Link  
https:// github.com/rudyraji17/Self Driving Car CARLA  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems designed to operate independently without human intervention  
- **Keywords**: autonomous driving, reinforcement learning, CARLA simulator  
- Additional relevant categories: Reinforcement Learning, Simulation  

## ✍️ Description  
This repository contains a reinforcement learning-based autonomous driving agent implemented in the CARLA simulation environment. It includes training scripts (`train.py`), a playback script (`play.py` for manual control), and model customization options through `models.py`. The project demonstrates both imitation learning and deep deterministic policy gradient (DDPG) approaches for controlling a self-driving vehicle. Visual results include GIFs showing different driving scenarios and performance charts illustrating training progress across various environments.

## 📘 Paper Source  
No paper or academic reference is explicitly cited in the README.  

### 🧠 Method / Approach  
The project employs **reinforcement learning** techniques to train an autonomous driving system within the **CARLA simulator**, which provides a realistic environment for testing self-driving cars. Key components include:

- **Imitation Learning**: A method where the agent learns by mimicking human driving behavior.
- **DDPG (Deep Deterministic Policy Gradient)**: A model-free actor-critic algorithm suitable for continuous action spaces, used here to optimize the vehicle's control policies.
- Customizable models are defined in `models/models.py`, allowing users to experiment with different neural network architectures.
- Training is initiated via `train.py`, while `play.py`
- The agent interacts with the CARLa environment to learn optimal behaviors through trial and error, guided by reward signals.

## 💡 How to use  
To run the project, follow these steps:

1. **Setup Environment**:
   - Install Python dependencies (e.g., `pip install -r requirements.txt`)
   - Ensure CARLA is installed and running locally. Refer to [CARLA documentation](https://carla.readthedocs.io/en/latest/) for setup instructions.

2. **Customize Settings**:
    - Modify parameters in `settings.py` to configure the training environment, such as the number of episodes, learning rate, etc.

3. **Run Training**:
```bash
python train.py 
```

4. **Play the Agent**:
Use `play` mode to manually drive or observe the trained agent’s behavior:
``` bash
python play.py
```

5. **Model Customization**:
Edit `models\models.py` or add new models to the `sources/models.py` directory to experiment different architectures.

6. **Visualize Results**:
- GIFs like `imitation.gif`, `avoid.gif`, and `straight.gif` show different driving behaviors.
- Performance charts in `result1.png`, `result2.png`, and others illustrate training metrics across environments.

### 📌 Notes:
- Ensure all assets (images, models) are correctly placed in their respective directories.
- The project assumes familiarity with CARLA and reinforcement learning frameworks.

## ⚙️ Citation  
No citation information or academic attribution details were found in the repository.