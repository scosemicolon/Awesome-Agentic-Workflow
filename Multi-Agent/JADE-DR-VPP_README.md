<!-- Original Repository Metadata
Repository: JADE-DR-VPP
URL: https://github.com/IngStefan/JADE-DR-VPP
Stars: 12
Language: Java
Description: Software for the use of Multi-agent Systems in Virtual Power Plants to realize Demand Response Mechanisms
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 19:42:23
-->

# JAD-E-DR-VP (0⭐)

## 🌐 Repository Link  
https:// github.com/ IngSteffan / JADE -DR -VPP  

## 🧩 Category  
**Primary category: Multi Agent**  
- Multi agent systems with several AI entities collaborating  
- ** Evidence:** Found keywords such as "Multi-agent System", "agents", "platform", and "agent system"  

## ✍️ Description  
This project provides tools for Demand response (DR ) aggregators or virtual power plant (V PP ) operators to implement a multi-agent system (MAS ) for utilizing DR mechanisms in the German energy market. It includes three main components: JADE _VPP, TU _Simulation, and Simulation. These components allow testing and running simulations using Java Spring Boot applications. A diagram illustrating the project structure is included in the README, though it is referenced externally.  

## 💡 Paper Source  
- [IEEE Paper](https :// ieeexplore .ieee .org / document / 92 12  16 8)  
- DOI: [Zenodo Badge](https: // zenodo .org/badge / 36 3 67 31   65 .svg)  

## 🔧 Method / Approach  
The project uses a **multi-agent system** implemented through **Jade**, a framework for developing multi-agent systems. The core component, **JAD_E_VPP**, serves as a platform where agents (such as VPP agents) are instantiated and managed. The system integrates with **Node-Red** for frontend visualization and allows for simulation scenarios. Key features include:  
- Standalone execution of the agent platform  
- External agent containers for TU simulations  
- Pre-generated data for TU agents instead of real-time frontend communication  
- Integration with Spring Boot for modular and scalable design  

## ⚙️ How to use  
1. Clone the repository:  
```bash
git clone https:// github .com / IngSt efan /JADE - DR - VPP
```
2. Navigate to the relevant project directory (e.g., `JADE _ VPP`, `TU _ Simulation`, or `Simulation`).  
3. Modify the `Startup.java` and `ContainerManager .java` files to configure agent behavior and connections.  
4. Run the Spring Boot application using the main class `mas.JADE _ VP P.Startup`.  
5. Ensure Node-Red is set up and running for frontend integration.  
6. For TU simulations, ensure IP addresses and configurations are correctly set in `Container Manager.java`.  

## 👨‍💻 Citation  
No citation information was explicitly provided in the repository. However, the IEEE paper titled *"Technical Implementation of This System"* may serve as a reference. For proper academic attribution, consult the full paper or contact the authors directly.