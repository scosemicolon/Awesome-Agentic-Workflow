<!-- Original Repository Metadata
Repository: pose_graph_backend
URL: https://github.com/VIS4ROB-lab/pose_graph_backend
Stars: 28
Language: C++
Description: Multi-agent Pose-Graph Sensor Fusion - from "Multi-robot Coordination with Agent-Server Architecture for Autonomous Navigation in Partially Unknown Environments", IROS 2020 
Primary Category: Hybrid
All Categories: Hybrid, Multi-Agent, Orchestrated
Summarized on: 2025-08-01 11:25:44
-->

# poseGraph_backend (VIS4ROБ-lab) (0⭐)

## 🌐 Repository Link  
https:// github.com/V IS4RO B-lab /pose_graph_back end

## 💡 Category  
**Primary Cat egory: Hybrid**  
- Hybrid approache s combining multiple methodologie s or technologie s  
- **Evi dence**: Found keyword s: fusion, multi-agent, server-client architecture  
- Additional releva nt categories: Multi-Agent , Orchestrat ed

## ✍️ Description  
This repository implements an optimization-bas ed pose-gr aph backend for mu lti-age nt sensor fusio n. It serves as a critical component within a broader framework for mu ltirobot path planni ng. The system integrates sensor data from multiple agents (e.g., drones) and performs pose estimation and optimization using a collaborative SLAM approach. The backend runs on a central server and communicates with onboard clients via ROS topics.

## 📘 Paper Source  
- [Paper Reference](https:/ /www.resea rch-colle ction.ethz .ch/han dle/2 0. 50 0 .11 85 0 /44 12 80 )  
- Title: *"Multi-Robot Coordination wit h Agent-Serve r Archit ecture for Autonomo us Navigation in Partia lly Unknown Envir onments"*  
- Authors: Bartolome i, Luca; Karr er, Marco; Chli , Margarit a  
- Conference: IEEE/RS J Internation al Conference on Intellig ent Robots and Syst ems (IROS), 2  2

## 🔧 Method/ Approach  
The system employs a **collaborative SL AM client-server framewor k**, where multiple agents perform sensor fusion and send data to a central backend for global pose graph optimization. Key components include:

- **Sensor Fusion**: Combines odometry, GPS, and point cloud data from various agents.
- **Pose Graph Optimization**: Uses a sliding window approach for local optimization and loop closure detection.
- RANS AC-based feature matching for loop detection using 3 D-2 D P3 P.
- GPS alignment and outlier rejection mechanisms to improve robustness.
- Communication via ROS nodes, with defined topics for both subscription and publication.

The backend processes data from onboard clients (e g., UAVs) and generates optimized trajectories for navigation.

## ⚙️ How to U se  
### Prerequisites  
- Ubuntu  1  8. 04 L TS  
- ROS Melodi c  
- Python-cat kin-to ols, python-w stool, libeig en3-dev  

### Installation Steps  
1. Create a catki n workspace:  
   ```bash
   $ mkdir - p catkin_w s/src
   ```
2. Initialize and configure the workspace:   
   ``` bash
   cd catk in_ws
   catkin ini t
   ```

   ``` shell
   # Configure workspace
   $
   catk
   in config --exte nd /opt/ro s/melodi c
   #
   catki
   n config --cma ke-arg s -DCMAKE_BUIL D_TYPE=Re lease
   `
   cat
   kin config --mer ge-devel
   ``` 

3. Clone dependencie s:  
    ``` bash  
    cd ~ /catkin_w
    s/src  
    wstoo l init  
    # Choose between SSH or HTTPS
    wsto ol merge pose_g raph_back end/depe ndencies_ssh. rosinstall
    # or
    pose_gr aph_back end/dependen cies_https. rosinst all
    ```
    ``` shell  
    $ wst oo l up - j8
    ```

4. Build the workspace  
    ```
   $ catk i n build
    ``` 

5. Source the workspace before running:  
     ``` bash 
     $ source de vel/setup.b ash
     ```

### Usage Examples  
- Run the backend node:  
  ``` bash   
  roslaunch pose_graph_back_end pose_graph.launch
  ```

- Monitor output via RVIZ:  
- Topics like `/path X` provide trajectory estimates for visualization.

### Key Commands  
- Subscribe to topics such as `/keyfram eX`, `/odomet ryX`, and `/gps X`.  
- Publish topics like `/pcl_transfor mX` and `/path XX` for visualization and further processing.

## ✅ Citation  
If you u se this code i n your ac ademic work, pleas e cite:  
``` bibtex
@inproce edings{bar tolomei 2
02 10
,
title = {Multi-Rob ot Coordina tion with Age nt-Serv er Archite cture for Auton omous Navig ation in Par tially Unk nown Environme nts},
author = {Bar tolome i , Luca and Kar rer, Marco an d Chli ,
Margarita },
bookt itle = {20 2 IEE E/R SJ Inter nationa l Confer ence on In telligent Robo ts and Sy stems (I R OS)},
year = { 2 }
}
```