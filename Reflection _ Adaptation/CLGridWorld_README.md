<!-- Original Repository Metadata
Repository: CLGridWorld
URL: https://github.com/LeroyChristopherDunn/CLGridWorld
Stars: 9
Language: Python
Description: Configurable Curriculum Learning Domain for Reinforcement Learning Agents. As specified by [Narvekar, Sanmit, Jivko Sinapov, and Peter Stone. "Autonomous Task Sequencing for Customized Curriculum Design in Reinforcement Learning." IJCAI. 2017.]
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Autonomous
Summarized on: 2025-08-01 22:43:02
-->

# CL GridWorld (⭐ 0)

## 🌐 Repository Link  
https:// github.com/Lero yChristopherDun n/CL GridWorld  

## 🧩 Category  
**Primary Cat egory: Reinforcement Learn ing**  
- Environmen ts for trainin g intelligent agen ts using reinforcemen t learning techniques  
- **Evidenc e**: Found keyword s: reinforcement learning, gym environment, grid world generation, curriculum learning  

## ✍️ Description  
CLGridWor ld is a configurable curriculu m learning domain designed for reinforce ment learning agents. It provides a flexible grid world environmen t where agents can learn to navigate, collect keys, unlock locks, and avoid pitfalls. The environmen tal dynamics include rewards for successful actions and penalties for failures, making it suitable for testing and developing RL algorithms. The project includes a Gym-compatible interface, allowing seamless integration with existing RL frameworks and agents. Visuals such as diagrams and images are included to illustrate the domain structure and rules.  

## 💡 Paper Source  
[1] Taylor, M., & Stone, P. (20 09). A Framework for St udying the Problem of Curric ulum Learning.  
[Lazari c, A. ( 2 01  1 ). A Survey on Reinfo rcement Learning. ]  

## 🔧 Method / Approach  
CL GridWorl d implements a customizable grid-based environmen nt for reinforcement learning. Key components include:  
- A **Gym environment** that subclasses `gym.Env` for compatibility with popular RL libraries.  
- Support for **curriculum learning**, enabling agents to progress through increasingly complex task sequences.  
  - Tasks involve navigating a grid, collecting keys, unlocking locks, avoiding pits, and achieving goals.  
   - Rewards are assigned for successfu l actions (+50  0 for key pickup, +1 00  for lock unlock), while penalties (-10 per step) apply to most actions.  
     - Falling into pits results in termination with a large negative reward (-20).  
- Flexible **grid world generation** via the `GridWorldGenerator`, allowing customization of:  
   - Grid size  
  -- Player start location  
  --- Key, lock (optional), and pit positions  
- Rules govern episode termination conditions, including collecting all keys, opening all locks, or falling into pits.  

This framework enables researchers and developers to test and refine RL strategies in a controlled, adaptable environment.  

### 📌 Key Features  
- Customizable grid world configurations  
- Integration with Gym and RL frameworks  
- Curriculum learning support  
- Reward and penalty structures for learning  
- Visual aids (diagrams, images) for clarity  

## ⚙️ How to U se  
### Installation  
1. Clone the repository:  
   ```bash
   git clone https:/ /github.com /LeroyChristo pherDunn /CLGridWordl .git
   cd CLGridW orld
   ```
2. Install dependencies:  
    ```bash  
    pip install - e .
    ```

### Usage Examples  
#### Generate a Complete Grid World (Key, Lock, and Pit)  
```python  
from clgr idworld.grid_worl_d_builder import GridWorldBuilder  
builder = GridWorldBui lder(grid_size=10, player_start=(1,1), key_loc=(5,5), lock_loc=(7,7), pit_start=(2,2), pit_end=(4,4))  
env = builder.build()  
```

#### Example Agent Interaction  
```pyth on  
import gym  
env  = gym.make('CLGridWo rld-v0')  
obs = env.reset()  
done = False  
while not done:  
 obs, reward, done, info = env.step(env.action_space.sample())  
 print(f"Obs: {obs}, Reward: {reward}")  
```
  
### Additional Commands  
- Run tests:  
```bash  
pytest
```
- View documentation and examples in the `colab demo.ipyn b` notebook.  

#### 📝 Notes  
- Requires Python 3.x  
- Compatible with popular reinforcement learning libraries (e.g., Stable Baselines, PyTorch, TensorFlow)  

## 👨‍💻 Citation  
No citation provid ed.  

---  
*Note: Some text was truncated due to formatting issues in the original README.*