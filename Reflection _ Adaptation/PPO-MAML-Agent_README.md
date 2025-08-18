<!-- Original Repository Metadata
Repository: PPO-MAML-Agent
URL: https://github.com/messlem99/PPO-MAML-Agent
Stars: 6
Language: Python
Description: Proximal Policy Optimization with Model-Agnostic Meta-Learning for Battery Energy Storage System Management in a Multi-Microgrid
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation
Summarized on: 2025-08-02 02:00:47
-->

# Proximity Policy Optimization với Model-Agnotic Meta Learning cho Quản lý Hệ thống Lưu trữ Năng lượng Pin trong một Hệ thống Vi-mạng Đa (0⭐)

## 🌐 Repository Link  
https:// github.com/messem99 /PPO-MALM-Agent  

## 🧩 Category  
**PrimaryCategory: Reflection&Adaptation**  
- Systems capabale of self reflection, learning and adaptation overtime  
- **Evidences**: Found keyword: adaptation

## ✍️ Description  
This project explores the integration của Proxim Policy Optimization(PPO) và Model-Agonistic Meta-Learn(MAML) để cải thiện hiệu suất và khả năng thích nghi của các thuật toán học tăng cường trong môi trường OpenAI gym tùy chỉnh. Mục tiêu là tạo ra một hệ thống có thể nhanh chóng thích ứng với các nhiệm vụ và tình huống khác nhau, đồng thời nâng cao hiệu quả và độ ổn định của chính sách học.

## 📘 Paper Source  
No paper sources mentioned

## 🔧 Method/ Approach  
The project combines two reinforcement learning techniques:  
1. **ProximalPolicyOptimization (PPOP)** - A policy gradient method known for its stability and sample efficiency.  
2. **Model-Agnosic MetaLearning (MAMl)** - Enables fast adaptation across different tasks by learning a meta-policy that can generalize across environments.  

The approach involves:  
- Setting up the custom OpenAIGym environment for battery energy storage systems.  
- Defining meta-learning hyperparameters like meta-learning rates, inner-loop learning rates, andbatch sizes.  
Implementing cloning of the PPOP model and performing inner-loop updates through reward collection and model optimization.  
Updating the original PPOPmodel via meta-grads accumulated from multiple task instances.  
Logging metrics with Tensorboard for visualization during training.  
Saving/loading models and testing their performance on the custom environment.  

## 💡 How toUse  
### Setup Environment  
Ensure Python 3.x is installed. Install required libraries:  
```bash
pip install torch gym tensorboard
```

### Training Process  
Run the training script:  
```
python train.py
```
Monitor training progress with Tensor Board:  
 ```
 tensorboard -- logdir=./ Logs
 ```

### Testing Model  
Load and test the trained agent:  
 ```bash
 python test.py
 ``

## ⚙️ Citation  
No citationprovided