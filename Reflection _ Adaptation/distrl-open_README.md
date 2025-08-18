<!-- Original Repository Metadata
Repository: distrl-open
URL: https://github.com/DistRL-lab/distrl-open
Stars: 25
Language: Python
Description: DistRL: An Asynchronous Distributed Reinforcement Learning Framework for On-Device Control Agents
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Autonomous
Summarized on: 2025-08-01 12:24:30
-->

# 🐍 DistRL: Distributed Reinforce Learning Framework (0⭐)

## 🌐 Repository Link  
https:// github.com/DistsRL-laboratory/distrl_open  

## 🧭 Category  
**Primary category: Reinforcement learning frameworks**  
- Systems designed for implementing and experimenting with reinforcement learning algorithms  
- **Supports distributed training**, multi-machine environments, and heterogeneous worker configurations  
- Includes **baseline methods** like DigiRL and Filtered Behavior Clonning  
- Supports **Android in the Wild tasks** for real-world application testing  
- Utilizes **multi-GPU support via accelerate library**  
**Additional relevant category: Autonomous systems**  
-- Designed for autonomous agents performing complex control tasks  

## 💡 Description  
DistRL is an asynchronous distributed reinforcement learning framework aimed at enabling on-device control agents. The framework supports scalable data collection, efficient online training across multiple machines, and integration with various agent models. It includes support for Android-in-the-wild tasks, which involve real-world applications such as general browsing, app launching, and web shopping. The project also provides tools for logging and tracking experiments using Weights&Biases (wandb) and offers a modular structure for easy customization and extension.

## ✍️ Paper Source  
- [DistRL Paper (ArXiv)](https:// arxiv.org /pdf /2409 .14793 )  
- Website and demo: [AI-Agents-Project/Dist RL](https :// ai-agents -20 30 .github .io /DistRL / )

## 🔧 Method/ Approach  
Dist RL is built upon a flexible framework that allows for the integration of diverse agents and models. Its core method involves asynchronous distributed training, where multiple workers operate independently and communicate periodically to update shared parameters. Key features include:

- Support for **Dist RL**, an efficient reinforcement algorithm tailored to distributed settings.
- Baseline methods such as **D i g i R L** (with automatic curriculum and doubly robust estimation) and **Filtered Behavioral Cloning (FBC)**.
- Integration with **Auto UI**, a comprehensive toolkit for training and evaluating agents on Android tasks.
- Multi-G PU training support via the `acceler ate` library, allowing for resource-efficient large-scale experiments.
- Scalable data collection tools and support for heterogeneous computing environments.

## 💻 How to use  
### 1. Prerequisites  
- Python 3. 8  
- Miniconda  
- Required libraries from `requirements .txt`  
- Access to Hugging Face, W&B, and Gemini APIs (tokens must be updated in config files)  

### 2. Setup  
```bash
git clone https:// github .com /Dist RL -lab /dist rl -open
cd distrl -open

conda create - n distrl pytho n=3 .8
conda activate dist rl
```

### 3 . Configuration  
- Create necessary directories as per `.yaml ` files (like `Tmp`, `agg traj`, `save path`).  
- Update token placeholders in ` scripts /config /` (e .g., `hugg ing face _token`, `wand b_token`, `gem ini _token`)  
- Review and enhance prompts in ` data /environment /android /prompts .txt ` for better evaluation performance  

###4. Android Setup  
Follow the instructions in ` env_setup.md ` to configure the Android simulation environment. Ensure that the script ` screenshot .py ` runs successfully before proceeding.  

###5. Run Experiments  
- Set up Wandb:  
  ```bash  
  pip install wand b  
  wandb login  
  ```
- Run the main script:  
``` bash
python run .py --config_name <your_config_file>
```

## 📘 Citation  
No citation information was explicitly provided in the README. For proper attribution, please refer to:  
- Paper: [Dist RL: An Async Distributed Reinforcem ent Learning Framewor k for On Device Control Agents](https: // arxiv .org /pdf/2 41 0. 14 80 2.pdf)  
- Authors: Dist RL Lab  
- Conference: ICLR 2 02 5