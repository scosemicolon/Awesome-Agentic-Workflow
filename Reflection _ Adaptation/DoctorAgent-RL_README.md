<!-- Original Repository Metadata
Repository: DoctorAgent-RL
URL: https://github.com/JarvisUSTC/DoctorAgent-RL
Stars: 14
Language: Python
Description: DoctorAgent-RL: A Multi-Agent Collaborative Reinforcement Learning System for Multi-Turn Clinical Dialogue
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Planning & Reasoning, Multi-Agent
Summarized on: 2025-08-01 17:39:06
-->

# Doctor Agent-RL 💡: Multi-Agents Collaborative RL for Clinical Dialogues (0⭐)

## 🌐 Repository Link  
https:// github.com/JavascriptUSTC /DoctorAgent -RL  

## 🧩 Category  
**Primary category:** Reflection & Adaption  
- Systems that learn from experience and adapt their behavior  
- **Supporting evidence:** Keywords like 'learning', 'reinforcement learning', and 'adaptive behavior' indicate the system evolves through interaction  
- Additional relevant categories: Planning &Reasoning, Mult-Agent  

## ✍️ Description  
DoctorAgent-Rl is a multi-agent reinforcement learning system designed to simulate and improve clinical dialogues by integrating medical knowledge into the decision-making process. It models doctor-patient interactions as dynamic, uncertain environments where agents continuously refine their strategies through reinforcement learning. The system includes a custom dataset called MTMedDialog, which enables realistic simulations of medical consultations. Visual elements such as architecture diagrams and performance graphs are included to illustrate the framework’s design and experimental outcomes.

## 📘 Paper Source  
- [ArXiv Preprint](https:/ /arxiv .org /pdf /25 05 .19 63 0)  
- Paper title: Likely related to the project name, though not explicitly stated in the README.  

## 🔧 Method/ Approach  
Doctor Agent- RL employs a multi-agents collaboration model consisting of three main components:  
1. **Doctor agent**: Performs diagnostic reasoning, asks targeted questions, and adjusts its strategy based on feedback.  
2. **Patient agent**: Simulated responses based upon medical history, symptoms, and progression.  
3. **Consultant evaluator**: Provides multi-dimensional rewards to guide the agents toward better performance.  

The system uses reinforcement learning techniques, specifically Group RelativePolicy Optimization ( GRPO), to iteratively update policies and optimize dialogue strategies. The framework emphasizes dynamic reward calculation, continuous learning loops, and integration of medical knowledge to enhance diagnostic accuracy.

## 💡 How to use  
To set up and run DoctorAgent-R L, follow these steps:  
- Clone the repository: `git clone https:// github .com /JarvisUST C /Doctor Agent -RL`  
- Install dependencies: Ensure Python environment is configured with required libraries (likely PyTorch, Transformers, etc.)  
- Load the dataset: Refer to DATASET.md for details on accessing and preparing the MTMed Dialog data.  
- Run experiment scripts: Execute the provided scripts to train and evaluate the agents.  
Note: Specific installation commands or dependency lists were not detailed in the provided README.

## ✅ Citation  
No citation information was explicitly provided in the repository. Users should refer to the associated paper on ArXiv for proper attribution.