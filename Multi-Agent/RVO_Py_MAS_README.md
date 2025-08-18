<!-- Original Repository Metadata
Repository: RVO_Py_MAS
URL: https://github.com/MengGuo/RVO_Py_MAS
Stars: 174
Language: Python
Description: Python Implementation of Reciprocal Velocity Obstacle for Multi-agent Systems
Primary Category: Multi-Agent
All Categories: Multi-Agent, Hybrid
Summarized on: 2025-08-01 01:08:48
-->

# RVO_Python_MAS (0 stars)

## 🌐 Repository Link  
https:// github.com/MenGuo /RVO Py MAS

## 💡 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple autonomous agents interacting in shared environments  
- ** Evidence:** Found keywords including "multi-agent", "collision avoidance", and "agents"  

- ** Additional relevant categories: Hybrid**  
  - The package supports both RVO (ReciprocalVelocityObstacles) and HRVO (Hybrid RVO), which are hybrid approaches combining different motion planning strategies  

## 📘 Description  
This repository provides a **plug-and play** Python implementation of the **Reciprocial Velocity Obstacles (RVo)** method for **multi-agent systems**. It enables collision-free navigation among multiple agents in complex environments while maintaining compatibility with existing control objectives. The package includes support for both RVo and HRVo methods, allowing flexible adaptation to various scenarios. A snapshot image illustrating agent behavior is included in the repository.  

## ✅ Paper Source  
- Reference to the original RVO paper:  
  ```
  @ARTICLE{
    8371440,
    author={Guo, Meng and Zavlanosi, Michael M.},
    journal={ IEEE Transactions on robotics },
    title={ Multirobot data gathering under buffer constraints and intermittent communication },
    year={ 2 01 8 },
    volume={ 34 },
    number={ 4 },
   pages={ 10 82 - 1 09 7 },
    doi={  11  0 . 1 / 1 T RO . 28 30 37 0 }
  }
  ```

## 🔧 Method/ Approach  
The package implements the **RVO (reciprocal velocity obstacle)** and **HRVO (hybrid reciprocal velocity obstacle) algorithms**, which are designed to enable smooth and collision-free movement of multiple agents. These methods calculate optimal velocities that avoid collisions while respecting the desired trajectory of each agent.  

Key features include:
- Support for arbitrary numbers of agents and static obstacles (circular or square).
- Minimal integration required; the output is a small adjustment to the desired control input.
- Efficient and scalable performance suitable for real-time applications.
- Integration with custom control logic via simple function calls.

## 🛠️ How to use  
### Installation  
- Clone the repository:  
```bash
git clone https:// github. com / Meng Guo / RVO Py Mas
cd RVO_PY_MAS/
```

### Usage Example  
```python  
from your_control_module import calculate_desired_velocity, update_position  
from Rvo import rvo_update  

# Step 1: Calculate desired velocity based on control objective  
desired_velocity = calculate_deserved_velocity(positions, control_input, max_speed)  

#Step 2: Apply RVO update to get adjusted velocity  
adjusted_velocity = rvo.update(positions , desired_velocity, workspace)  

 # Step 3: Update positions using adjusted velocity   
new_positions = update_position(positions_, adjusted_velocity, time_step)
```
For more details, refer to the example script at [example. py](https:/ / github. co m / MengGu o / R VO_Py MAS / blob / master / example. py).

## 🧾 Citation  
No direct citation provided. However, the package is inspired by the original **RVo** and HRvo research published in the following paper:  

```
https:// www. cs. unc. edu / ~ geom / R Vo / icra2  2 pdf
```

Users are encouraged to cite the original research when applicable.