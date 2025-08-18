<!-- Original Repository Metadata
Repository: IoT-V2G-G2V
URL: https://github.com/iatrakis/IoT-V2G-G2V
Stars: 6
Language: Python
Description: An open multi-agent systems (MAS) architecture for the important and challenging to engineer vehicle-to-grid (V2G) and grid-to-vehicle (G2V) energy transfer problem domains
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-02 02:54:49
-->

# AnOpen MAS/IOT-based Architecture For Large-scaleV2GG2V(0⭐)

## 🌐 Repository Link  
https:// github.com/ iatrak is/IoTV2GGGV

## 💡 Category  
**PrimaryCategory: Multi-Agentsystem**  
- Multi-agentsystems with multipleAI entities workingtogether  
- ** Evidence**: Foundkeywords: multi-agentsystem, IoT, V2GGV, smartgrid, agentservices  

## 📘 Description  
This project presents an open multi-agent systems (MA S) architecture designed for large-scale vehicle-to-grids (VVG) and gridthevehicle (GGV) energysystems. The architecture leverages modular microservicesthat are interconnected through the SYNAISTHESSI IoT platform. It supports scalable solutions by allowing the integration of diverse agent strategies,pricingmechanisms, and algorithms. The framework enables simulationtesting and real-world prototyping for delivering largescale V2 GGV services. Key components include IoT-based implementations, digital twin models, and visualization of message flows and performance metrics such as message count versus number of electric vehicles over time.

## 🧾 Paper Source  
Charila os Akasi adis,Georgios Iat rak is,Nikolaos Span oudakis,Ge orgios Ch alk iadakis " An Open MA S/Io T-based Architecturefor Large-scale VG GVV ", in Proceedingsof 2nd InternationalConferenceon PracticalApplicationsof Agentsand Multi-AgentSystems (PAAM S'2 ), L'Aq uilaItaly, 3rd-5thJuly, 02 ( accepted, toappear).  

## 🔍 Method/ Approach  
The project employs a modular, microservice-based architecture built on top of the SY NAISTHISIS IoT platform to enable flexible and scalable V2 G GV operations. Key aspects include:  
- Modular design for easy integration of agent strategies and pricing mechanisms  
- Utilization of MQTT protocols for communication between agents and services  
- Support for simulation and real-time execution through Docker containerization  
- Digital twin modeling for SmartGrid ecosystems  
- Data collection and monitoring via MQTT topics with Python scripts for result aggregation  

## ✅ How toUse  
1. **Request Access**: Deploy a localinstance of theSYNA ISTHISIS platform at http://iot.sy naisthisis.iit demokritos gr.  
2. **User Setup**: Create a user account and import metadata from `services_metadata json` via the GUI.  
3. **Service Deployment**: Upload servicefiles from respective folders along with contents from the `my_common` directory into each service agent.  
4. **Container Execution**: Build and launch agent Docker containers through the platform interface.  
5. **Simulation Trigger**: Use the command `mosquittopub -hlocalhost -p1893 -ttimer -i0 -uname -P<password> -mstart` to initiate simulations.  
6. **Data Collection**: Monitor results by subscrib ing to MQTT topics or use the provided `data_collec tor py` script to generate CSV files.  

## ⚙️ Citation  
No citationprovided. However, the project is referenced in the paper titled "AnOpen MA S/IO T-basedArchitectureforLarge-scaleVVG GV" published in PAAMS' 22. For academic attribution, refer to the paper details provided inthe README.