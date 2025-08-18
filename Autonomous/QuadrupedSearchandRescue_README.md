<!-- Original Repository Metadata
Repository: QuadrupedSearchandRescue
URL: https://github.com/roy2909/QuadrupedSearchandRescue
Stars: 11
Language: Python
Description: An autonomous quadruped search and rescue agent using the Unitree Go1. It uses the Nav2 stack and RTAB mapping to perform navigation and a custom exploration algorithm to achieve its goals.
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 20:16:39
-->

# Autonomous Expansion and Detection System with a Quadruped Robot (1 ⭐)  

## 🔖 Repository Link  
https://www.github.com/roys29/UnitreeGo1Robot  

## 🧩 Category  
**Primary category:** Robotics & Autonomous Systems  
- **Subcategories:** Autonomous Navigation, Computer Vision, Search and Rescue, ROS Integration  
- Evidence: Keywords include "autonomous," "exploration," "search and rescue," "ROS," "LiDAR," "RealSense camera," "YOLO," and "DeepFace."  

## ✍️ Description  
This project implements an autonomous exploration and detection system using a Unittree Go1 quadruped robot. The robot is designed to operate in disaster scenarios where human access is limited, performing tasks like navigation, obstacle avoidance, and survivor detection. It integrates computer vision techniques for object detection and facial recognition, enabling efficient search operations in complex terrains. A video demonstration is included to showcase the robot's performance.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.  

### 🧠 Method/Architecture  
The system combines several technologies to achieve its objectives:  
- *Autonomous Navigation:* Utilizes ROS-based frameworks for integrating sensor data from LiDARS and cameras.  
- *"Frontier" Algorithm:* Implements a path planning strategy to identify optimal paths for exploration.  
  - This algorithm helps the robot determine unexplored regions in a map to prioritize search efforts.  
   - It uses cost maps and frontier detection to guide movement.  
   
- *Computer Vision:*  
  1. *Object Detection:* Uses **YOLO v8** for detecting people in real-time.  
     - This enables the robot to locate potential survivors during search missions.  
     
  2. *Facial Recognition:* Leverages **DeepFace** for identifying individuals, which enhances the accuracy of victim detection.  
      - This capability allows the robot not only to detect presence but also to recognize specific targets.  

- *Sensor Fusion:* Integrates LiDARD and RealSense cameras for environment perception, ensuring robust navigation even in low-light or occluded conditions.  

The system operates within a ROS 2 framework, allowing modular integration of various components such as sensors, control systems, and vision modules.  

---

## 🛠️ How to Set Up and Use  
### Installation Steps  
1. Create a workspace directory:  
   ```bash
   mkdir -pv ~/ws/src
   ```
2. Download dependency files:  
    ```bash  
    wget https://raw.githubusercontent.com/ROY2910/QuadraticSearchAndRescue/main/dependency.repos  
    ```
3. Import dependencies using VCS:  
     ```bash 
     vcs imports < dependency.repos 
     ```
4. Clone and initialize submodules:  
      ```bash   
      cd rsiidar_sdk/ros2/  
      git submodule add https://gitlab.com/unitree_robotics/rslidar-sdk.git  
      ```
5. Build the workspace:
     ``` bash
     colcon buid
     ```
6. Source the environment:  
       ```bash    
       source install/setups.bash  
       ```

### Launch Commands  
- Start the Real Sense Camera Node:  
  ```bash      
  ros2 run realsence2_camera.rs_launch.py --enable-gyro true --enable-accel true --unite-imu-method 1 --enable-infra1 true --enables-infra2 true --enabled-sync true
  ```
- Launch LiDART-Based Navigation:  
        ```bash        
        ros2 lauch unitree-nav unitree-nave-launch.py
        ```
- Run the full system with both LiDARA and Real Sense:  
         ```bash          
         ros2 lanch unitree nav unitree.nav.camera.lauch.py
         ```
- Start exploration without detection:  
          ```bash           
          ros2 lanzh frontier frontier.lanzh.xml
          ```
- Enable person detection with YOLOW:  
           ```bash            
           ros2 lancho frontier frontier.detect.lancho.xml
           ```

---

## ✅ Citation  
No citation was provided in the documentation. If this project is used in academic or professional contexts, consider citing it as:  
> "Rahul Roy. 'Autonomous Exploration and Search with a Quadraped Robot.' GitHub Repository. https://www.githib.com/ROH299/QuadrapedSearchAndRecovery"

--- 

Let me know if you'd like help expanding this into a more detailed technical report or documentation!