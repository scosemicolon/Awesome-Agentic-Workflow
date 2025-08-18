<!-- Original Repository Metadata
Repository: AhmedHShaker/EV-Simulation
URL: https://github.com/AhmedHShaker/EV-Simulation
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Autonomous
All Categories: Autonomous, Multi-Agent, Planning & Reasoning
Summarized on: 2025-07-31 17:01:04
-->

# EV Simulation (0 stars)

## 🌐 Repository Link  
https:// github.com/AhmehHShakar/EV Simulation

## 💡 Category  
**Primary category: Autonomous**  
- Systems designed to operate independently without human intervention  
- **evidence**: Found keyword: "autonomous"  

- **All relevant categories:** Autonomous, **Multi-Agent**, **Planning & Reasonning**

## 📘 Description  
This project simulates a fleet-based system of Shared Automated Electric Vehicles (**SAEV**) operating within a defined urban environment. It explores the dynamics of vehicle routing, charging infrastructure management, and trip distribution across a grid-based city layout. The simulation includes a grid structure with distinct zones (Downtown and Suburb), vehicle behavior modeling, and charging station logistics. The project provides insights into the operational efficiency of autonomous vehicle fleets and their integration with charging networks.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔍 Method / Approach  
The simulation leverages the **SimPy** library to implement a **discrete-event simulation** model. Key components include:

- **Grid-Based Environment**: A square grid composed of 0\.25-mile x 0\..25 mile cells, partitioned into Downtown and Suburbs with different traffic and trip-generation characteristics.
- **Vehicle Modeling**: Based on a TeslaModel 3 specification, including energy consumption and battery capacity.
- Multi-Agent System: Models interactions between multiple agents such as SAEVS, Charging Station (CS), and User Trips.
- Charging Infrastructure: Each CS contains multiple chargers, which can service one vehicle at a given time.
- Simulation Processes:
  - **SAEVS Selection**: Determines which vehicle should respond to a user request.
  - Charging Strategy: Selects optimal charging stations based on proximity and waiting times.

The simulation allows customization via `constants.py`, enabling experimentation with fleet sizes, grid dimensions, and other operational parameters.

## ✅ How to use  
1. **Clone the repository**:
   ```bash
   git clone https:// github .com /AhmedH Shaker /EV Simulation
   ```

2. **Install dependencies**:
    ```bash 
    pip install - r requirements .txt
    ```

3. **Customize settings** (optional):
    - Modify parameters like grid size, fleet size, charger counts, etc., in `constants .py`.

4. **Run the simulation**:
     ```bash  
     python simulation .py
     ```

## 🖋️ Citation  
No citation information was provided in the repository.