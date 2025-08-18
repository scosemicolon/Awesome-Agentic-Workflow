<!-- Original Repository Metadata
Repository: ros_gui
URL: https://github.com/shashankvkt/ros_gui
Stars: 9
Language: Python
Description: A ROS based Graphic User Interface to collectively control a multi-agent robotic system
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 23:19:37
-->

# rosGui (0 stars)

## 🌐 Repository Link  
https:// github.com/sh ashankv kt/ros_gui  

## 🧩 Category  
**Primary category: Multi-agent Systems**  
- Multi-Agent systems with distributed control over multiple robotic agents  
- **Supporting evidence**: Project focuses on controlling multiple robots via a GUI interface; uses namespaces for individual robot identification; includes features for commanding all robots or individual ones  

## ✍️ Description  
This repository provides a **ROS-based Graphical User Interface (GUI)** designed to control **multi-agent robotic systems**, specifically focusing on **detachable modular robots** capable of **cooperative climbing** and **multi-agents exploration**. The GUI allows users to send directional commands (forward, backward left, right) and specific actions (servo, screwing) to either all robots simultaneously or to individual robots. It also includes screenshots illustrating the GUI layout and functionality. The implementation relies on **ROS Indigo** and integrates with **QtWidgets** for UI components.  

## 💡 Paper Source  
- Research reference: [Detachable Modular Robots for Cooperative Climbling and Multi-Agent Exploration](http://robotic s.ii it.ac.in /people/har sha.turl apati/ DCMR/icra 17 .html)  
- This paper serves as the conceptual foundation for the project  

## 🔧 Method/Architecture  
- Built using **ROS (Robot Operating System)**, specifically **ROS-Indigo**  
  - Utilizes `roscore` for central communication  
  • Implements a **GUI-based interface** using **rqt_mynpkg**  
    - Features two main checkboxes:  
      - *Command all Robots* – sends commands to all robots at once  
      — *Command Individual Robots* - selects a specific robot and sends commands  
  * Uses **ROS parameters** to determine whether a motion should be executed (TRUE/FALSE)  
  — Commands are translated into Python scripts (`motor_move.py`) running on Raspberry Pi clients  
  – Communication between the GUI and robots is handled through **ROS topics and parameters**  
– Relies on **QtWidget** for GUI rendering, though compatibility may vary across ROS versions  

## ⚙️ How to use  
### Installation Steps  
1.Install **ROS-indigo** on your system  
2.Create and set up a **catkin workspace**  
3.Clone the repository into the `src` folder:  
```bash
git clone https:/ /github.com /shashank vkt/ros gui.git
```
4.Compile the package:  
```
catkin_make
```

### Execution Steps  
5.Start the ROS master node:  
 ```bash
 roscore
 ```
6.Run the GUI application:  
 ```
 rqt –standalone rq t_myp kg
 ```
7.On the Raspberry Pi (client):  
   a. Set the `ROS_MASTER_URI` to match the server’s IP address:  
     ```
     export ROS_MASTER_URL=http:// <server_ip>
     ```
   b. Copy the `motor_move .py` script to the RaspberryPi  
   c. Execute the script:  
       ```
       python motor _move.py
       ```
8.Use the GUI to send commands to the robots (forward/backward/left/right/servo/screwing).  

### Notes  
- Ensure all devices are on the same **wireless network**  
— Adjust the code for **ROS version compatibility** (QtWidgets vs QtGui)  
— Screenshots included in the README illustrate the GUI interface and its functionalities  

## 👨‍💻 Citation  
No citation information was explicitly provided in the repository. For academic referencing, consider citing the referenced paper:  
[Detachable Modu lar Robots for Coopera tive Climbing an d Multi-Ag ent Explorat ion](http ://robotics .iiit .ac .in /people /harsha .turlap ati/DC MR/icra _17 html)  

---  
Let me know if you'd like further details or assistance with setting up this project!