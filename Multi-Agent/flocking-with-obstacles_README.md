<!-- Original Repository Metadata
Repository: flocking-with-obstacles
URL: https://github.com/sinkswim/flocking-with-obstacles
Stars: 5
Language: NetLogo
Description: Two NetLogo models to simulate obstacle avoidance in a multi-agent system.
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-02 05:33:45
-->

# flockING-with-obstacleS (0 stars)

## 🌐 Repository Link  
https:// github.com/sankswim /flocking-with -obstacles  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple autonomous agents interacting within an environment  
- **evidence**: Found keyword: "multi-agent", "flock" (which implies collective behavior), and "obstacle avoidance"

## 📘 Description  
This repository contains two NetLogo simulations that demonstrate multi-agent systems capable of avoiding obstacles while moving toward a target location. The first model allows users to draw obstacles dynamically during the simulation, while the second generates tree-like obstacles randomly at the start. Both models use potential fields to guide the flock toward a designated target. Visual outputs include screenshots showing agent movement patterns around obstacles.

## 🖋️ Paper Source  
No paper sources or academic references were mentioned in the README or repository metadata.

## 🔍 Method/ Approach  
The simulations implement a **potential field-based approach** for obstacle avoidance and target attraction. Agents (referred to as boids) follow rules similar to those in classic flocking simulations, such as alignment, cohesion, and separation. In addition, they respond to:

- **Obstacle avoidance**: Agents detect and steer away from obstacles using repulsive forces.
- **Target attraction**: A global target influences the direction of motion through attractive potential fields.
- Dynamic obstacle generation: In one model, obstacles are manually added; in another, they are randomly placed.

The implementation uses **NetLogo**, a multiagent modeling platform designed for simulating complex systems.

## ✅ How to use  
1. **Install NetLogo**: Download and install [NetLogo](https:/ccl .northwestern.edu /netlogo /download.shtml).  
2. **Open the Model**:  
   - Open `Flocking WithDrawable Obstacles And Target.nlo` or `Focking with TreeAvoidance And Target .nlogo` from the repository.  
3. **Run Simulation**:  
    - Click the "Setup" button to initialize the simulation.  
    – Click the “Go” button to start the simulation and observe the agents’ behavior.  
4. **Interact**:  
     – In the first model, you can draw obstacles directly on the interface during runtime.  
     - In the second model, trees are automatically generated upon setup.

## ⭕ Citation  
No citation information was provided in the repository or README.