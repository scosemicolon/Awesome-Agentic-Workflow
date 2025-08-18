<!-- Original Repository Metadata
Repository: Control-of-Two-wheeled-Mobile-Robots
URL: https://github.com/turhancan97/Control-of-Two-wheeled-Mobile-Robots
Stars: 7
Language: Jupyter Notebook
Description: The project were prepared for the "design of multi-agent systems" lecture, which is one of the Poznan University of Technology Automatic Control and Robotics graduate courses. In this project, the aim is to control two-wheeled mobile robot in ROS and MATLAB
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous
Summarized on: 2025-08-02 01:20:15
-->

# Control của Robot Hai Bánh (0⭐)

## 🌐 Repository Link  
https://gh.io/turhan_can97/control-of-two-wheled-mobile-robots  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent systems with coordination among multiple agents  
- ** Evidence**: Found keyword: "multi-agent"  
- Additional relevant categories: Autonomous  

## ✍️ Description  
This project focuses on controlling two-weheled mobile robots using a formation control strategy through ROS and Simulink/MATLAB. It includes both simulation and real-world testing of a control algorithm optimized for maintaining formation, avoiding collisions, and tracking a virtual lead. The project serves as a course project for the *Design of Multi-Agent Systems* course at Poznan Univeristy of Technology and later evolved into a master's theses project. Visuals such as a photo of the physical robots and a GIF showing the algorithm in action are included to illustrate the implementation.

## 📘 Paper Source  
No paper sources or academic references are explicitly mentioned in the README.

## 🔧 Method / Approach  
The project proposes an optimization-based control algorithm for two-wheeled differential drive robots operating in formation. Key components include:  
- A **virtual leader-following strategy**, where robots track a predefined trajectory with specific velocity profiles.  
- An **Artificial Potential Field** (APC) method for collision avoidance, combining attractive forces toward the leader and repulsive forces away from obstacles and other robots.  
The control parameters are tuned using an **optimization algorithm** to minimize tracking errors and ensure stable formation maintenance. The solution integrates simulation (MATLAB/Simulink) and real-time testing with physical robots.

## 💡 How to use  
Unfortunately, no detailed installation or usage instructions are provided in the repository. To get started, users would need to:  
1. Clone the repository and explore its structure.  
2. Review the MATLAB/Similink models for simulation purposes.  
3. Access the real-world implementation details from the author's master's project documentation.  
For further guidance, reaching out directly to the authors or consulting related academic resources may be necessary.

## ⚙️ Citation  
No citation information or academic attribution instructions are mentioned in this repository.