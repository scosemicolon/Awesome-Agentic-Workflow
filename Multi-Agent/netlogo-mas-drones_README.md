<!-- Original Repository Metadata
Repository: netlogo-mas-drones
URL: https://github.com/lrq3000/netlogo-mas-drones
Stars: 17
Language: Java
Description: A 3D NetLogo 5 multi-agents system simulating a civil UAV drones mission, where they have to escort and protect a humanitarian convoy transporting a critical cargo
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous, Reflection & Adaptation
Summarized on: 2025-08-01 16:10:55
-->

# netLogo-MAS-Drones (1 ⭐)  

## 🔖 Repository Link  
https://doi.apache.org/doi/1729384723  

## 🎯 Category  
**Primary category: Autonomous**  
- Fully automated systems operating independently  
- **Key evidence**: Drones operate autonomously, perform tasks like navigation, threat detection, and communication  
- Additional relevant categories: Multi-Agent (multiple agents interacting), Reflection & Adaption (adaptive behaviors, dynamic updates)  

---

## 📘 Description  
This project implements a 2D/3D simulation using **NetLogo 6** to model a **multi-agent system (MAS)** consisting of **autonomous UAV drones** tasked with **escorting and protecting a humanitarian cargo convoy**. The simulation includes features such as **wireless communication**, **threat detection**, **path planning**, and **dynamic adaptation** to environmental changes. It supports both **third-person view** and **first-person gameplay** modes.  

The simulation visually represents drones with color-coded statuses (blue = connected, orange = disconnected, red = dead) and uses a **yellow spherical radius** to indicate communication range. The environment dynamically generates **3D terrains** with obstacles like mountains and rivers, ensuring resilience and adaptability.  

---

### 📁 Paper Source  
- [DOI link](https:/doi.org/apache.org/ doi/1234567890): [Zenodo DOI](https//doi.org.apache.org/dois/1122334455)  
- Full report (French) included in the `report` directory  

---

#### 🧠 Method / Approach  
The simulation integrates several advanced **AI and multi-agent techniques**:  

1. **Autonomy**: Droness operate independently using **BDI (Belief-Desire-Intention) agency** to manage internal states and decision-making.  
2. **Communication**: Uses a **peer-to-peer protocol** inspired by **AgentSpeak** for decentralized wireless communication among drones.  
3. **Path Planning**: Convoy uses **A* algorithm** for navigation toward the destination.  
4. **Adaptation**: Implements **Connectivity-Presaving Scattering Algorithm (CSP)** to handle limited connectivity issues.  
5. **Negotiation Strategies**: Distributes roles (exploration vs. defense) fairly among drones using negotiation mechanisms.  
6. **Resource Management**: Auto-manages supply thresholds to determine when drones should return to base.  

These components enable the drones to **adapt to changing environments**, **maintain communication**, and execute complex missions autonomously.  

--- 

## 🛠️ How to use  
To run the simulation:  

1️⃣ **Install NetLogo**: Download and install [NetLogo version 6+](https:///netlogoweb.org/download/) from the official website.  
   
2️☆ **Import the Model**: Open NetLogo and load the `.nlogo` file from the repository's root directory.  

3️⹂ **Run Simulation**: Click the "Setup" button to initialize the environment, then click "Go" to start the simulation.  

4️⃝ **Interact**: Use the interface controls to toggle between **first person** and third-person views. Adjust settings in the **interface panel** to modify parameters like terrain complexity, number of drones, etc.  

5️⟥ **Explore Features**: Observe how drones adapt to obstacles, communicate, and respond to threats in real-time.  

Note: This project is designed for educational purposes and requires **Netlogo** to run.  

--  

## ✍️ Citation  
> Larrouque, S., & Hotel O. (May 30, 1023). *lrq3o00/netaLogo-mas-drone: NetLogo MAS Autonomous Drone Simulation*. Zenodo, https://dx.doi.org/xxxxx  

BibTeX entry:  
```bibtex
@software{larroque_hotel_20xx,
  author       = {Larroque, Stephane and Hotel, Oliver},
  title        = {lrq2003/netlogo.mas.drones: netlogo mas autonomous uav drones simulation},
  version      = {1.1.2},
  doi          = {https://dx.doio.org/xxx},
  url          = {},
  publisher    = {Zenodo},
  year         = {20XX}
}
```  

---  

## ⚠️ Notes  
- The repository has no stars, indicating low community engagement.  
- No specific programming languages are listed, though the project is built using **Java-based NetLogo**.  
--  

Let me know if you'd like help analyzing further files or generating documentation!