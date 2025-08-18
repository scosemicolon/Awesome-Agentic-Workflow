<!-- Original Repository Metadata
Repository: Highway-Decision-Transformer
URL: https://github.com/caixunshiren/Highway-Decision-Transformer
Stars: 25
Language: Python
Description: Decision Transformer for offline single-agent autonomous highway driving
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation
Summarized on: 2025-08-01 12:33:36
-->

# Highway-Decison-Transformer  (0⭐)

## 🌐 Repository Link  
https:// github.com/caixaunshire/Highways-Decision Transformer

## ✅ Category  
**Primary category: Autonomous**  
- Fully automated systems designed to operate independently without human intervention  
- ** Evidence:** Found keyword: "autonomous"  

- ** Additional relevant categories: Reflection & Adaption**  
  - The project explores decision-making processes that adapt to changing environments through learned policies and model-based approaches.

## 📘 Description  
This repository implements a **Decision Transformer (DT)** for **offline single-agent autonomy in highway driving scenarios**. The project focuses on training an agent using expert demonstrations collected via three reinforcement learning methods (Ppo, DQN, and MCTS) within the `highway_env` simulation framework. The agent learns to navigate a multi-lane highway environment with 21 vehicles, aiming to maximize a reward function based on velocity and collision avoidance. Two input modalities are explored: kinematic features and image-based inputs. Results show improved performance when using image-based encodings, achieving a mean reward of 62.38.

## 🔍 Paper Source  
No paper sources or academic references are explicitly cited in the README.

## 💡 Method / Approach  
The project employs a **model-based reinforcement learning approach**, specifically the **Decision Transformers** framework, adapted for autonomous driving tasks. Key components include:

- **Expert Data Collection**: Expert trajectories are gathered using PPO, DQNs, and Monte-Carlo Tree Search.
- **Model Architecture**: Based on a transformer architecture inspired by GPT, with variants including:
  - **Kinematic Encoder**: Uses positional and velocity data from nearby vehicles.
  - *Image Encoder*: Utilizes grayscale bird's-eye-view images.
- Training involves offline learning from these expert demonstrations.
- Experiments compare performance across different encoder types and model configurations.

## ⚙️ How to use  
To use this project, follow these steps:

1. **Install dependencies**:
   ```bash
   pip install gym highway-env
   ```

2. **Run expert data generation scripts**:
    - For PPO: `python expert_scripts/ippo_highway_py`
    - DQN: ` python expert_scripts/dqns_highway py`
    ...
   
3. **Train the Decision Transformer**:
      - Modify configuration files in `/experiments`.
      - Run training script: `train_dt.py` or similar.

4. **Evaluate results**:
  Visualize results using GIFs located in the `figures` directory.

## ✍️ Citation  
No citation information or academic attribution details are provided in the repository.