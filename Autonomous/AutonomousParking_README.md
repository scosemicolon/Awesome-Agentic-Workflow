<!-- Original Repository Metadata
Repository: AutonomousParking
URL: https://github.com/danliukuri/AutonomousParking
Stars: 12
Language: C#
Description: Simulation of car parking in different parking lots using Unity ML-Agents
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation
Summarized on: 2025-08-01 19:18:06
-->

# Autonomous Parking (0⭐)

## 🌐 Repository Link  
https:// github.com/danieliukuri /AutonomousParking  

## 🧩 Category  
**Primary category: Autonomous**  
- Fully automated vehicle control systems  
- ** Evidence:** Found keywords related to autonomous behavior and decision-making  
- Additional relevant categories: **Reflection & Adaptability**  
  - The project includes methods for adapting models to different environments and improving performance over time  

## ✍️ Description  
This project explores the use of **reinforcement learning** to develop an autonomous parking system for vehicles. It demonstrates how an intelligent **agent** can learn to navigate complex parking scenarios with high precision. The system integrates **Unity** for simulation and uses **neural networks** to enable adaptive decision-making. The project is part of a **bachelor’s thesis** in Information Management Systems at KPU, Ukraine. Visual assets include mockups of parking layouts and Unity scene previews, which help illustrate the simulated environments.  

## 💡 Paper Source  
No paper sources or academic references are explicitly mentioned in the README.  

---

## 🔍 Method/ Approach  
The project employs **reinfocement learning** techniques to train an **intelligent agent** to perform autonomous parking tasks. Key aspects of the method include:  
- Utilizing **Unity ML-Agents** for environment interaction and training  
- Implementing **neuroevolution** or **deep Q-learning** to optimize decision-making processes  
- Using **pre-trained neural networks** for model inference and real-time control  
- Adapting models to new environments through iterative training and refinement  
- Leveraging **Unity's physics engine** for realistic vehicle dynamics and collision detection  

The system is designed to operate in **simulated environments**, allowing for safe experimentation without physical hardware.  

--- 

## 🛠️ How to use  
### Prerequisites  
- Install **Unity Hub** and set up a compatible version of **Unity Editor**  
   - Recommended: Unity 2D or 3D version supporting ML-Agent integration  
- Download and import the **TextMeshPro Essentials** package via `Window > TextMesh Pro > ImportTMP Examples andExtras`  
- Set up **Python** environment with required packages:  
  ```bash
  pip install torch tensorflow mlagENTS
  ```

### Setup Steps  
1. Clone or Download the repository  
2. Open the project in Unity  
3. Navigate to the `Assets/ MLAgents/ Training/ Scripts/` folder for training scripts  
4. Run the training script using the command:  
   ```bash  
   mlagent-learn
   ```
   - A successful setup will display the **Unity logo** in the terminal  

### Demonstrate the Model  
1) Switch to the dedicated **demonstration app branch**  
2) Build the application in Unity to generate an executable  
3) Run the demo to observe the trained model performing parking tasks  

### Notes  
- The original **Google Colab** training workflow is outdated and may not function reliably  
- Local training is recommended for stability and reproducibility  

---

### 📜 Citation  
No citation information or academic attribution details are provided in the repository.