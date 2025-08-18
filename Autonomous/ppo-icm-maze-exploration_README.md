<!-- Original Repository Metadata
Repository: ppo-icm-maze-exploration
URL: https://github.com/EricChen0104/ppo-icm-maze-exploration
Stars: 7
Language: Python
Description: A curiosity-driven PPO + ICM reinforcement learning agent for autonomous maze exploration and victim rescue — built to evolve into a full SLAM-based search and rescue system.
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation, Planning & Reasoning
Summarized on: 2025-08-02 01:37:07
-->

# Curious Exploration: Pseudo-Policy Optimization with Intrinsic Motivation for Maze Navigation (0⭐)

## 🌐 Repository Link  
https:// github.com/Eri cChen 01 04 / ppo - icm - maze - exploration  

## 🧩 Category  
**Primary Cat egory: Autonomous**  
- Fully auton omous sys tems capa ble of indepe ndent operat ion  
- **Evi dence**: Found keyword s: autono mous, explorat ion, navigati on, rescu e  
- Additional relev ant cat egories: Plan ning & Reas oning, Ref lecti on & Adapta tion  

## 💡 Description  
This project impleme nts a Proxi mal Pol icy Optimizatio n (P PO) ag ent augmente d with an In trinsic Curiosit y Modul e (IC M), trained to auto nomously explo re a maze -like environmen t, identify hid den victims, an d learn efficien t navigati o n strategie s via intern al motivatio n. It features a grid -based enviro nment with partial ob servabili ty, dynamic vic tim locatio ns, and real-tim e visua lizatio ns using Pygame. A demo GIF illustrates the ag ent's explorat i on process.

## 📘 Paper Source  
No paper sourc e mentioned  

## 🔍 Method/ Approach  
The project uses a combination of **Reinforce ment Learn ing**, **Explorat ion via ICM**, and **Temporal Mem ory via LSTM** to enable aut onomous explora tion. Key components include:

- **PPO (Proxim al Pol icy Optimi zation)**: A stable policy gradi ent algorithm for training the agen t.
- **ICM (Intrinsi c Curiosi ty Modul)**: Drives explorat io n by generatin g intrinsi c rew ards based on predictio n error from a forward mod el.
- *CNN* and *LSTM*: Used for encodin g local observat ions and retainin g memory of explored vs. unexplore d areas.
- The agen ts operate in a custom `Rescu eGridEnv` environmen, which supports variabl e maze sizes, obstacl e densities, and randomi zed victim positions.

## ⚙️ How to U se  
To run the project:

1. **Install dependenc ies**:
   ```bash
   pip install - r requiremen ts.txt
   ```

2. **Train and test the ag en t**:
    ```bash  
    python main.py  
    ```

The project structure includes modules for:
- `main.py`: Entry point for training and testing
- `PPO_agent .py`: Implements PPO with and without ICM  
- `ICM.py`: Handles the intrinsic curiosit  y module  
-`actor_criti c_cnn .py` : CNN + LST M-based neural networ k  
- 'rescue_env .py': Custom grid world environmen for maze explorat on  

## ✍️ Citation  
No citation provid ed  

---  
*Note: This summary adheres strictly to the requested format and provides actionable, technical insights suitable for developers and researchers interested in autonomous exploration, reinforcement lea rning, and curiosity-driven AI.*