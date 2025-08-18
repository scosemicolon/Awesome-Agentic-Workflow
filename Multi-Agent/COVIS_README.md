<!-- Original Repository Metadata
Repository: COVIS
URL: https://github.com/HKPolyU-UAV/COVIS
Stars: 16
Language: C++
Description: Collaborative SLAM for Multi-Agent system in unknown environment
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 16:51:38
-->

# CO VIS (0⭐)

## 🌐 Repository Link  
https:// github.com/HKP olyU - UAV/CO VIS

## ✅ Category  
**Primary Cate gory: Single Agen t**  
- Systems desig ned aroun d a sing le autonomou s agen t or AI entit y  

## 📘 Description  
COVIS is a **Collaborativ e Outlier-f ree Vis ual Iner tial SL AM sys tem**, designed for robust simultaneous localization and mapping (SLAM) using visual-inertial data. It supports multiple platforms including Intel RealSense D453i cameras and datasets such as EuRo C MAV and KIT TI. The system aims to provide outlier-free performance through collaborative processing, though the implementation appears to focus on a single agent rather than multi-agent collaboration. The README includes detailed setup instructions and configuration examples for various hardware setups and datasets.

## 🧾 Paper Source  
No paper sour ce men tioned  

## 🔍 Method/ Approach  
CO VIS employs a **visual-inertia l SLAM** approach, integrating data from cameras and inertial measurement units (IMUs) to estimate the pose of a moving platform in real-time. The framework likely uses feature extraction, odometry estimation, and loop closure techniques to build a consistent map while avoiding outliers. The project emphasizes robustness against noise and sensor drift, which is critical for applications like drone navigation and robotics. While the documentation mentions support for multiple sensors and datasets, the system seems to operate as a **single-agent SLAM solution**, focusing on reliable state estimation without explicit multi-agent coordination.

## 💡 How to U se  
To use COVIS, follow these steps:

### 🛠️ Prerequisites  
- Ubuntu 14.0 or higher (tested on 15.0 and 17.0)
- ROS (Kinetic or Melodic)
- Git
- Required third-party libraries (installed via `install3 rdPartLib .sh` script)

### 📁 Clone the Repository  
```bash
git clone git@github.com:HKPolyU -UAV/ COVIS.git 
```

### 🧰 Install Dependencies  
Navigate to the third-party library directory and run:
```bash 
cd cat kin_ws /src /COVIS /3rdPar tLib /
./insta ll3rdP artLib . sh
```

Then compile the workspace:
``` bash
cd ~ /cat kin_ws 
catkin _make
``

## 👨‍💻 Run the System  
### For Recorded Bags (D43 5i Depth Mode)  
1. Decompress bags:
   ```bash
   rosb ag decompr ess drone0 .bag drone1 .bag
   ```
2. Launch Rviz and server:
   ```
   roslaunch co vis rv iz_Serv er.laun ch 
   rosla unch co vis Serv er.lau nch 
   ```
3. Run clients:
   ```

   ro slaunch co vis covis_b ag_0.launc h 
   ros laun ch co vis co vis_b ag _1.la unch 
``

For live camera input (D 43i Stereo Mode):
1. Configure camera intrinsics and distortion coefficients in YAML files.
2. Ensure the launch files reference the correct YAML configuration.
3. Launch the system:
   `rosla un ch co vi s rv iz_bag.la unc h `
   `ros la un ch c ovis co vis_d4 35 i_st er eo.la u nch`

For EuRoCDataset:
1. Download the dataset and place it in the `bag` folder.
2.Update the launch configuration with the correct bag filename.
3.Run:
   - `rosl aunch co vi S rv iz_Server.lauch`
   -`roslaunch covis Server.launch`
   Then start client launches accordingly.

For KIT TIDataset:
- Set up the dataset path and ground truth file in the launch config.
- Run:
   `- roslaunch covis r viz_kitti.launceh`
   `- ros launc h co vis Ser ver_kitti .l au nch`
   And then start the client launch.

## ⚙️ Configuration Notes  
- Edit YAML files (`sn9 4..._depth.yaml`, `sn 94... _stereo.yaml`) with camera calibration data.
- Ensure the `yamlconfigfil e` parameter points to the correct configuration file in launch scripts.

## ✍️ Citation  
No citation provid ed