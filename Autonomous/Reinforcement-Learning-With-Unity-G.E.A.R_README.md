<!-- Original Repository Metadata
Repository: Reinforcement-Learning-With-Unity-G.E.A.R
URL: https://github.com/dtransposed/Reinforcement-Learning-With-Unity-G.E.A.R
Stars: 35
Language: Python
Description: A prototype of an autonomous agent for garbage collection.
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation, Planning & Reasoning
Summarized on: 2025-08-01 09:34:08
-->

# Reinforce Learning WithUnity - Garage Evaporate Autonomous Robot(0 ⭕)

## 🌐 Repository Link  
https:// github.com/d transposed/ Reinforcement-L earning-With- Unity-G.E.AR

## ✅ Category  
**PrimaryCategory: Reflection&Adaptation**  
- Systems capabale of self reflection, learning and adaptation overtime  
- ** Evidence**: Found keyword: learning  
- Additional relevant categories: Autonomous,Planning & Reasonning  

## 📘 Description  
This project implements an autonomous intelligent agent called G.E.AR (Garage Evaporation Autonomous Robot) designed to collect garbage while avoiding collision with static object in a simulated environment resembling a German Oktoberfests tent. The agent utilizes camera RGB-D input for navigation and employs reinforcement learning techniques to adapt its behavior over time. The project includes both training and inference capabilities, along with semantic segmentation networks for environmental perception. Visual elements such as screenshots of the training interface and environment layout are included to aid understanding.

## 🧾 Paper Source  
No paper sources mentioned  

## 🔍 Method/ Approach  
The project leverages **Reinforce Learning** with **Unity ML-Ageants Toolkit** to train an autonomous agent. Key components include:  
- An **environment** built in Unity simulating a real-world scenario with dynamic and static objects.  
- A **custom semantic segmentation network (SegNet)** for object recognition and scene understanding.  
  - This network is trained separately using the **Semantic Segmenation Suite**.  
    - It processes RGB-D camera inputs to identify and classify objects.   
- **Proximal Policy Optimization (PPO)** algorithm for training the agent's decision-making policy.  
      - The agent learns to navigate, avoid obstacles, and collect garbage through trial-and-error interactions.  
        - The training process involves adjusting neural network weights to maximize reward signals.  
          - Rewards are given for successful garbage collection and penalized for collisions.  
            - The project supports two modes:  
              - Default mode using built-in semantic segmentation.  
              -, Custom mode integrating an external SegNet model for enhanced perception.  

## 💡 How toUse  
### Installation Steps  
1. Install **Unity 2D and ML-Agent Toolkit** from [here] (https://git hub.com/ Unity-Technologie s/ml-ag ents/blob/m aster/docs/Instal lation.md)  
2. Install OpenCV via `sudo apt get install python opencv`  
3. Clone the repository and ensure all dependencies are properly fetched (some files may require manual download due to LFS issues).  

### Setup Instructions  
1.Open the `/unity-environ ment/g ear-unity` project in Unity.  
2.Replace the standard ML-Agent library with the custom version provided in the repo.  
3.Place the pre-trained model (`latest_model_Ecoder-Decoder Skip Dataset.ckpt`) in the correct directory.  
4.Modify the `trainer_controller.py` script to point to the correct model path.  

### Training &Inference  
#### Training  
Run the command:  
```bash  
ml agents learn trainer_config.yml --run id=test_run--train -- slow  
```  
#### Inference  
1.Set the Brain Type to `Internal` in `Academi /Brain`.  
2.Drag the pre-train model `PPO.bytes` into the Graph Model.  
Run simulation to observe the robot's behavior.  

#### Custom Semantic Segmentatio  
1.Change the camera type in `Hug gerAgent` from `Segmentation Camera One Hot` to `RGB Camera`.  
1.Adjust the brain settings to match the resolution of the Segnet output (513 x 521).  
2.Disable black and white conversion for accurate color-based segmentation.  

 ## 📜 Citation  
No citation provid ed