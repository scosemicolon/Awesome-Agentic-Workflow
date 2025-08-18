<!-- Original Repository Metadata
Repository: AgentPlatooning
URL: https://github.com/VerifiableAutonomy/AgentPlatooning
Stars: 10
Language: Java
Description: BDI agent codes for autonomous vehicle platooning
Primary Category: Autonomous
All Categories: Autonomous, Hybrid
Summarized on: 2025-08-01 21:09:38
-->

# Agentplatooning(0 ⭕)

## 🌐 Repository Link  
https:// github.com/ Verifiable Autonomy / AgentPlatoo ning

## ✅ Category  
**Primary category: Autonomous**  
- Systems designed for self-directed operation without human intervention  
- ** Evidence:** Found keywords such as "autonomous vehicle", "platoon", and "agent-based model"  

- ** Additional relevant categories: Hybrid**  
  - Combines autonomous decision-making with external coordination mechanisms  
  -- ** Evidence: ** Mention of "hybrid agent-based model"

## 📘 Description  
This repository provides implementation details and guidelines for developing and verifying a hybrid agent-Based platoonin g system for autonomous vehicles. It includes instructions for running simulations using TORCs, regenerating verification results, translating agent models into untimed automatons, and accessing Uppala l and UDP models for both simulation and real-world testing. The project also links to demonstration videos showcasing real hardware and simulation tests of autonomous vehicle Platooning.

## 🧾 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.

## 🔍 Method/ Approach  
The project employs a **hybrid BDI (Belief-Desire-Intention)** agent model for autonomous vehicl e platooni ng. This involves:

- ** Simulation Setup:** Using TORCS (The Open Racing Car Simulator) along with Simu link tools for vehicle dynamics and control.
- ** Verification:** Utilizing MCAP L (Multi-Agent Coordination and Planning Library) and AJPF (Agent Java Pathfinder) for formal verification of the plato oning behavior.
- Model Translation: Converting agent models to untimed Automata for visualization and analysis via Graphviz.
- Real-world Testing: Providing UDP models and hardware integration guides for deployment on real robotic platforms like Jaqu ar Rovers.

## 💡 How toUse  
### Prerequisites  
Ensure you have Git installed and configured on your system.

### Steps to Run Simulation  
1. Clone required repositories:
   ```bash
   git clone https:/ /github.com /Verifiable Autonom y/mcap l
   cd mcapl
   ```

2. Clone this repository:
   ```
   git cl one https:// github .com /Verifi ableAutonomy /AgentPlat oo ning
   ```
   
3. Move the `plato on ing` folder into `mcapl /src /examples /eass`.

4. Clone the Simu lin k Robot for TO RCS repository:
    ```
    git clone h ttps://github.co m /TORCSLink
    ```

5. Follow usage instructions in the Sim ulink Robot repo to run TORCS and Simul ink together.

6. Clone additional control system repository:
     ```
     git clone ht tp s://github. com /Veri fiableAutonomy //AutonomousPlat ooning/tree /AgentImplement ation
     ```

7. Run `MCAPL` with a `.ail` file:
    ```bash 
    ./run-AIL scenario6 .ail
    ```
    
### Steps for Verification  
1.Clone MCAP l:
    `git clone https ://github.com/V erifiableAutonom y /mcapl`

2.Clone this repository and add the `AgentVerification` folder to `m capl / src /examples/verification /e ass`.

3.Run MCAPl with:
    ```
    ./r un-JPF platoon .jpf
    ``` 

### Steps For Automaton Translation  
1.Follow the verification steps above to generate state files.

2.Run the translator tool:
    - Path: `AgentTo AutomatonTranslation / TranslatorAgentToAuto maton.java`
    - Input files:
        - `perception _list.txt`
        - Perception types (input/output beliefs)
        - State perceptions and transitions (from AJPF output)
    - Output files:
         - Translated states and transitions
         - A DOT file (for Graphviz visualization)

### Accessing Models  
- Uppal l model: Navigate to `UppaalP latooningModel` folder.
- UDP model: Located within the main repository.

## ⚙️ Citation  
No citation information was provided in the repository.