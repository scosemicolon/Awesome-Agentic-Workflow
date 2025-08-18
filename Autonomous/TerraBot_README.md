<!-- Original Repository Metadata
Repository: TerraBot
URL: https://github.com/reidgs/TerraBot
Stars: 10
Language: Python
Description: Software for the Autonomous Agents Terrabot Project
Primary Category: Autonomous
All Categories: Autonomous, Human-in-the-Loop
Summarized on: 2025-08-01 21:08:32
-->

# AutonomousAgents TerraBot (0⭐)

## 🌐 Repository Link  
https://.github.com/reiags/TerraBott

## 💡 Category  
**Primary category: Autonomous**  
- Fully automated systems that operate independently without human intervention  
- **Key evidence**: Project title includes "Autonomous Agents", and the system controls environmental conditions in a greenhouse autonomously  
- Additional relevant categories: **Human-in-the-loop**

## 📘 Description  
This project involves developing an autonomous agent system called TerraBot to manage a greenhouse environment. The system uses various sensors (temperature, humidity,
light, soil moisture, weight, water level, and camera) to monitor plant growth conditions and employs actuators (fans, LEDs,
and water pump) to maintain optimal environments for growing radishes and lettuces over a two-week period. The project provides tools for simulating and testing the system, including a simulator with configurable settings like speed and baseline files.

## 🧾 Paper Source  
No paper sources or academic references were explicitly mentioned in the documentation.

## 🔍 Method/Architecture  
The TerraBot system is built around a modular ROS-based architecture consisting of several nodes:

1. **TerraBOT Node**: Central node responsible for processing sensor inputs and issuing actuator commands. It accepts command-line arguments and supports runtime commands for interaction.
2. **Arduino Node**: Interfaces with hardware components such as sensors and motors.
3. **Agent Node**: Implements the decision-making logic for controlling the greenhouse environment, including an interactive agent for manual control.

The system communicates through topics defined by message types such as `Int32`, `Float32` and `String`. Sensors provide data about the internal state of the environment, while actuators allow adjustment of environmental factors. A simulator enables testing under controlled conditions, supporting features like time acceleration and baseline configuration.

## ✅ How to use  
### Installation  
To install TerraBot, follow the instructions in the `docker/Dockersetup.md` file for setting up the system using Docker. This allows running the software locally or on a Raspberry Pi connected to the greenhouse.

### Running the System  
1. Start the simulator by executing the commands described in the "Running the simulator" section.
2.Use the TerraBOT node with command-line options to initialize the system.
3.Control the system via runtime commands such as:
   - `DELAY`: Delay execution for a certain amount of time
   - STOP/QUIT: Terminate the process
   – VARIABLES: Set variable values
   − WHENEVER: Execute actions based on conditions
   — WAIT: Wait for a condition to be met
   • ENSURE: Ensure a condition holds true
   ▪ SET: Modify variables
   ◆ PRINT: Output debug information

### Testing  
Use test files located in the Terra Bot directory to evaluate system behavior under different scenarios. These include testing delays, stopping processes, managing variables, and ensuring correct responses to events.

## ⚙️ Citation  
No citation information was provided in the repository.