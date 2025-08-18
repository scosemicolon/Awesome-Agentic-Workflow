<!-- Original Repository Metadata
Repository: UB-ANC-Emulator
URL: https://github.com/jmodares/UB-ANC-Emulator
Stars: 21
Language: C
Description: An Emulation Framework for Multi-Agent Drone Networks
Primary Category: Multi-Agent
All Categories: Multi-Agent, Hybrid, Planning & Reasoning
Summarized on: 2025-08-01 14:03:15
-->

# UB-Anc Emulator 0 ⌛

## 🔖 Repository Link  
https:// github.com/j modares/ UB- ANC- Emulator  

## 🎯 Category  
**Primary category: Multi-agent**  
- Multi-Agent systems with coordinated drone networks  
- **Other relevant categories:** Hybrid, Simulation, Planning and Reasoning  

## ✍️ Description  
The UB-A NC Emulator provides a flexible framework for simulating multi-agent drone networks. It enables the design, implementation, and testing of missions involving one to multiple drones in a software environment. The emulator supports both low-fidel ity and high-fidel i ty simulations, including integration with ns-3 for advanced network modeling. It offers extensibility for connecting to external hardware and facilitates collaboration between robotics and networking researchers.

## 📘 Paper Source  
[J. M odares, K. Da nt u, and N. M astronar de, " Simulating Unmanned Aerial Vehicle Swarms with th e UB-AN C Emulator", International Journal o f Micro Air V ehicles, vol . 1 2, April, 2 01 9]( https:// doi.org /10 .11 77 /17 56 82 93 19 83 76 68 )

## 🔧 Method/ Approach  
The emulator is built around a modular architecture that allows customization of flight dynamics, network behavior, and mission execution. Key features include:

- **Multi-Agent Support:** Simulates multiple drones (agents) with customizable IDs and behaviors.
- **Flight Dynamics:** Supports both low- and high fidelity flight models, with optional integration with QGroundControl and physics engines.
- - **Network Simulation:** Integrates with ns -3 for detailed network modeling, including interference, latency and protocol effects.
- Extensibility: Allows connection to real-world hardware for hybrid simulation scenarios.
- Mission Execution: Uses scripts and configuration files to define agent behaviors and missions.

## 💡 How to U se  
### Installation Steps  
1. **Prerequisites:** Install required packages on a 6 4-bit Debian-based system (e. g., Ubuntu  1.6.4):
   ```
   sudo apt -get update && s ud o apt - get upg rade
   sudo ap t -get install build - essential \
       libgl 1 -mesa -dev li b sdl2 - dev pytho n -future \
       l ib fontc onfig 1 dbus -x11 g eo clue curl gi t ne tcat xv fb
   ```

2. **Build Process:** Run the build script from the root directory:
   ```
    cd ~
    mkdir ub - anc && cd u b - anc
    curl -s SL \
        https :// raw .githubusercontent.com /j modares /UB - ANC - Emulator /master /script /build _emulator.sh \ 
        | bash 
   ````

3. **Access Serial Port:** Add user to dialout group:
   ```bash
   sud o usermod  -a  -G d ia lout $ USER
   ``` 

### Configuration  
- Agents are defined in the `objects` directory, with each subdirectory representing a drone (`mav_XXX`).
- Each agent requires:
  - `agent`: Mission executable
  -`arducopter`: Firmware for flight control
  `- `copter. par m`: Default parameters for the firmware.

## ✅ Citation  
[Cite as per the original paper:]  
J. Modare s, N . Mastr onar de , and K . Dant u, "Si mulating Unm anned A erial V ehicle S warms w ith the UB - ANC Em ulator", Int ernation al J ournal of Mi cro Air Vehi cles, vol 12, Apri l 2o19. DOI: [10 17.77/1768 29 318 37 66 9] (https:// doi .org /1 0.  27/ 1017 / 1836 7 89 )