<!-- Original Repository Metadata
Repository: AndreaVidali/Deep-QLearning-Agent-for-Traffic-Signal-Control
URL: https://github.com/AndreaVidali/Deep-QLearning-Agent-for-Traffic-Signal-Control
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Autonomous
Summarized on: 2025-07-31 17:50:43
-->

# Deep-Q-Learning-Agent for Traffic-Signal Control (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/ AndreeaVidai/Deep-Q-Learing-Agent-for-traffic-signal-control  

## 🧩 Category  
**Primary category: Reinforcement learning**  
- Systems that learn optimal actions through interaction with an environment  
- **Key evidence**: Implementation of Deep Q-Networks (DQN) for traffic signal control  
- Additional relevant categories: Autonomous systems, Intelligent transportation systems  

## ✍️ Description  
This repository implements a **deep Q-learning agent** designed to optimize traffic signal timing at intersections. The agent uses **SUMO (Simulation of Urban Mobility)** as the traffic simulation tool and learns to select the best traffic light phases to improve overall traffic flow. The project includes both training and testing scripts, along with configuration files to customize the behavior of the agent.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.  

### 🧠 Method / Approach  
The project employs **Reinforcement Learning (RL)**, specifically **Deep Q-Learnign (DQL)**, to train an agent that controls traffic signals. Key components include:  

- **Q-Learning Algorithm**: The agent learns a policy that maximizes cumulative rewards by choosing the best action (i.e., traffic light phasing) based on its observations of the traffic state.  
- Deep Neural Network: A **neural network** is used to approximate the Q-function, enabling the agent to generalize across different traffic scenarios.  
  - Two models are implemented: one for training and one for inference/testing.  
    - `Model` class: Defines the neural net architecture and provides methods for training, prediction, and weight saving.  
      - Uses TensorFlow/GPU for efficient computation.  
        - Requires CUDA and cuDNN support for GPU acceleration.  
          - Tested with **TensorFlow 2.x**, **Python 3.x**, and **SUMOL 1.x**.  
            - Compatible with **Anaconda** environments.  
              - Installation instructions include setting up a conda environment with TensorFlow-GPU.  
                - Recommended hardware: **NVIDIA GPU** for faster training.  
                  - Training speed: ~25 seconds per epoch, with total training time around 40 minutes for 50 epochs.  
                    - Simulation is handled via **SUMOGUI** when enabled, though it’s noted to be slower than background processing.  
                      - The agent interacts with SUMOL using the **Simulation class**, which manages the environment state, reward calculation, and action execution.  
                        - Includes methods like `_get_state`, `_set_green_light`, and `_replay`.  
                          - Experience Replay is implemented via the **Memory class**, storing past experiences to improve learning stability.  

#### 📦 Code Structure  
- `training_main`: Main script for initiating training sessions.  
   - Trains the agent over multiple episodes, saving results periodically.  
     - Stores output in directories like `./model/models_x/`.  
       - Includes graphs, data logs, and saved models.  
         - Testing is performed via `testing_main`, which runs a single evaluation episode.  
           - Results are saved in `./models/models_x/test/`.  

## ⚙️ How to use  
### Prerequisites  
- Install **Anacond** and create an environment with **CUDA-enabled TensorFlow-GP**U.  
```bash
conda create -n tf_gpu python=3.8
conda activate tf_gpu  
conda install pytorch torchvision torchaudio cudatoolkit=11.3 -c pytorch
```
- Install SUMO from official website: https: // www.dlr. de / ts / en / desktopdefault. aspx?tabid=9893&16891_read=41101  
- Ensure **GPU drivers** and CUDA toolkit are installed for optimal performance.  

Steps to Run:  
1. **Clone or download** the repository.  
2. Navigate to the project directory in terminal.  
3. Run the training script:  
``` bash
python training-main.py
```  
4. For testing, run:  
   ```bash
   python testing-main.py  
   ```

### Configuration  
- Modify `training_settings.in` and `testing_settings.ini` to adjust hyperparameters such as learning rate, discount factor, exploration strategy, etc.  
   
### Notes  
- GUI visualization is optional and may significantly slow down training. Enable it by setting `gui = True` in `training-settings.ini`.  
- Model checkpoints are saved automatically in `model/model_*` folders.  

---

## 📘 Citation  
No citation information was provided in the repository or README.  

---  
**Note**: The repository appears to be a simplified implementation derived from the author's **master thesis**, suggesting potential for further expansion or academic application.