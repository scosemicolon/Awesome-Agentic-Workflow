<!-- Original Repository Metadata
Repository: Self-Play-TicTacToe-AI-ML-Agents-
URL: https://github.com/Sebastian-Schuchmann/Self-Play-TicTacToe-AI-ML-Agents-
Stars: 37
Language: C#
Description: A Self Play reinforcement learning Agent learns to play TicTacToe using the ML-Agents Framework in Unity. 
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 09:02:06
-->

# Self-play TicTac Toe AI (Self-Play ML-Agent) (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/ Sebassian-Schucmann/SelF-Play_TicTacToE_AI_ML_Agents-  

## 🎯 Category  
**Primary category: Autonomous**  
- Systems that operate independently without human intervention  
- **Other relevant categories:** Planning & reasoning, Reflection and adaptation  

## ✍️ Description  
This repository implements a self-play reinforcement learning agent for playing Tic Tac Toe using Unity and ML-Agens. The project includes both pre-trained models for inference and training scripts to evolve the agent’s decision-making capabilities. It features a Unity environment with animated visuals and a GIF demonstrating gameplay. The system allows users to train agents from scratch or use existing models to challenge them.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

### 🧠 Method/ Approach  
The project employs **self-play reinforcement-learning**, where an AI agent learns by playing against itself. The implementation uses **ML-Agens**, a toolkit developed by Unity Technologies for training intelligent agents. Key components include:  
- A Unity-based environment for Tic TacToe gameplay  
- ML-Agent trainer configuration (`Tic TacToe.yaml`) defining hyperparameters and training behavior  
- Pretrained models for immediate use  
- Script to reduce graphics settings during training to optimize performance  

The agent learns through **reinforcement learning**, improving its strategy over time via trial-and-error interactions within the game environment.  

---

## 🛠️ How to use  
### Prerequisites  
- Unity 210.01.1f1+  
- Python 2.x (tested with 3.x)  
- `ml-agents` Python package (v0.24.1+)  
- TensorFlow 2.X  

### Installation Steps  
1. Clone the repository:  
   ```bash
   git clone https:// github .com/ Sebastian-Schuermann/Self-play-Tic Tac Toe-AI-Ml-Ag ents -
   ```

2. Install required packages:  
    ```bash 
    pip install mlagents tensorflow==2.4.0
    ```

3. Navigate to the `runs` directory:  
     ```bash  
     cd Self- Play-Tic-Tac-Toe-AI -ML-A gents-/ ML-A g ents runs
     ```

4. Run the trainer:  
      ```bash   
      mlagent-learn .. /ML-A gent s config /Tic-T ac-Toe.yaml -- run-id = "Tic -Tac -Toe -0"
      ```

5. Open Unity Editor, press Play, and watch the agent learn.  

For inference:  
Launch Unity, play the game, and test against the trained model.  

---  

## ⚙️ Citation  
No citation information or academic attribution details were provided.  

> Note: The repository appears to be incomplete or outdated given the lack of recent activity and potential version mismatches. Users are advised to verify compatibility with current ML-Agen versions.