<!-- Original Repository Metadata
Repository: Deep-QLearning-Agent-for-Traffic-Signal-Control
URL: https://github.com/AndreaVidali/Deep-QLearning-Agent-for-Traffic-Signal-Control
Stars: 461
Language: Jupyter Notebook
Description: A framework where a deep Q-Learning Reinforcement Learning agent tries to choose the correct traffic light phase at an intersection to maximize traffic efficiency.
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Autonomous
Summarized on: 2025-07-31 22:34:02
-->

# Deep-Q-Learning-Agent for Traffic-Signal Control (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/ AndreeaVidai/Deep-Q-Learnin-Agent-for-traffic-Signal-control  

## 🧩 Category  
**Primary category: Reinforcement learning**  
- Algorithms that learn optimal actions through interaction with an environment  
- **Key evidence**: Implementation of deep Q-learning for traffic signal control  
- Additional relevant categories: Autonomous systems, Intelligent transportation systems  

## ✍️ Description  
This repository implements a **deep Q-learning reinforcement learning agent** designed to optimize traffic signal timing at intersections. The agent learns to select the most efficient traffic light phases to improve overall traffic flow. The implementation uses **SUMO (Simulation of Urban Mobility)** as the traffic simulation tool and integrates with **TensorFlow** for deep learning. The project includes both training and testing scripts, along with configuration files to customize the simulation parameters.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.  

### 🧠 Method/ Approach  
The project employs **deep reinforcement learning**, specifically **Q-learning**, to train an agent to make decisions about traffic light phasing. Key components include:  
- A **neural network** (defined in `model.py`) that approximates the Q-function, mapping states to action values.  
- An **experience replay buffer** (`Memory` class) to store past experiences for stable learning.  
  - Samples are added using `add()` and retrieved via `sample()`.  
- The agent interacts with a **SUMOL-based traffic simulation** through the `Simulation` class.  
    - The `run()` method simulates one episode, interacting with SUMOL via functions like `_get_state`, `_set_green_light`, and `_replay`.  
    ```python
    # Example of adding a sample to memory
    def add(self, state, action, reward, next_state, done):
        ...
    
    # Sample retrieval from memory
     def sample(self, size):
         ...
    ```
- Training is conducted using the `training_main` script, which runs multiple episodes and saves results periodically. Testing is performed using `testing_main`.

## 🛠️ How to use  
To use this project, follow these steps:  

### Prerequisites  
- Install **Anaconda** from [here](https:/www. anaconda.com/ distribution/#download- section)
- Install [SUMO](https: / www.dlr. de/ts/en/ desktopdefault. aspx?tabid=98 83&16 93 1_read=41 00 0)  
- Ensure you have access to an **NVIDIA GPU** for faster training (optional but highly recommended)  

### Installation Steps  
1. Create and activate a new conda environment:  
   ```bash
   conda create -- name tf_gpu python=3. 7
   activate tf_gpu  
   con da install tensorflow- gpu
   ```

2. Clone the repository:  
```bash
git clone https:// github. com/ AndreaVidal/ Deep-QL earning-Agent-for -Traffic-Signal-Cont rol
cd Deep- QLearning-Agent-for Traffic-Sign al-Control
```
3. Run the training script:  
```
 python training_main. py
````

4. For testing, run:  
`python testing_main. p y`

### Configuration  
Modify the ` training_settings.ini` and `testing_settings. ini` files to adjust parameters such as:  
  ```ini
  [Settings]
  gui = True  ; Enable GUI visualization (slower)
  num_episodes = 1  ; Number of training episodes
  ```

## 📘 Citation  
No citation information was provided in the repository.  

---  
**Note**: The repository appears to be a simplified implementation derived from the author’s master thesis. It provides a solid foundation for exploring deep reinforcementlearning applications in intelligent transportation systems.