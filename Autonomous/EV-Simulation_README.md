<!-- Original Repository Metadata
Repository: EV-Simulation
URL: https://github.com/AhmedHShaker/EV-Simulation
Stars: 9
Language: Python
Description: Simulating a Shared Autonomous Electric Vehicle (SAEV) fleet with Charging Stations (CS). Explore multi-agent interactions, test scenarios, and optimize charging strategies in this SimPy-based simulation.
Primary Category: Autonomous
All Categories: Autonomous, Multi-Agent, Planning & Reasoning
Summarized on: 2025-08-01 22:50:04
-->

# EV Simulation (0 stars)

## 🌐 Repository Link  
https:// github.com/AhmehHShakar/EV Simulation

## ✅ Category  
**Primary category: Autonomous**  
- Systems designed to operate independently without human intervention  
- ** Evidence**: Found keyword: "autonomous"  

- ** Additional relevant categories: Multi-Agent**, Planning &Reasoning  
- Multi-Agent: The simulation involves multiple interacting agents (vehicles, charging stations, users)  
- Planning & Reasong: The model includes decision-making processes such as route selection and charging strategy optimization  

## 📘 Description  
This project simulates a fleet autonomous electric vehicle (SAEVS) operating within a grid-based environment. The simulation explores the behavior of shared autonomous electric Vehicles (SEAVS), their interaction with charging infrastructure, and the dynamics of trip generation and vehicle routing. The model incorporates a grid structure with distinct urban and suburban zones, and features a dynamic charging infrastructure with multiple chargers per station. The project uses the Simpy library to implement a discrete-event simulation, enabling the modeling of complex agent interactions and decision-making strategies.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔍 Method / Approach  
The simulation employs the **SimPy** framework to model a **multi-agent system** consisting of autonomous vehicles, charging infrastructure (stations and chargers), and user-generated trips. Key components include:

- **Grid-Based Environment**: A square grid divided into cells representing different geographical zones (Downtown and Suburbs).
- **Vehicle Modeling**: Based on a Tesla model 3 specification, including energy consumption and battery capacity.
- **Trip Generation**: Varies by location, with different rates for downtown and suburb areas.
- Two main simulation processes:
  - **SAEVElection**: Selecting the best vehicle to fulfill a user request.
  - Charging Strategy: Optimizing charger selection based on proximity and waiting times.
- Customizable via `constants.py` for varying simulation scenarios.

## 💡 How to use  
1. **Clone the repository**:  
   ```bash
   git clone https:// github .com /AhmedH Shaker /EV Simulation
   ```

2. **Install dependencies**:  
    ```bash  
    pip install - r requirements .txt
    ```

3. **Customize settings**:  
     Modify parameters in `constants .py` such as:
     - Number of grid Cells
     - Fleet Size
     -- Number of Charging Stations
     --- Charger Count per Station
     ---- Trip Generation Rates
     ----- Vehicle Speed

4. **Run the simulation**:  
      ```bash   
      python simulation .py
      ```

## 🖋️ Citation  
No citation information was provided in the repository.