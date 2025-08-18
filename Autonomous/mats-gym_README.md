<!-- Original Repository Metadata
Repository: mats-gym
URL: https://github.com/AutonomousDrivingExaminer/mats-gym
Stars: 39
Language: Python
Description: Multi Agent Traffic Scenario Gym: A scenario-based training and evaluation framework for CARLA.
Primary Category: Autonomous
All Categories: Autonomous, Multi-Agent, Planning & Reasoning
Summarized on: 2025-08-01 08:45:17
-->

# Multi-Agent Traffic Scenario gym (0 stars)

## 🌐 Repository Link  
https:// github.com/AutomotiveDrivingExaminers/mats_gyms

## 💡 Category  
**Primary category: Autonomous**  
- **Fully autonomous systems**: The project focuses on training and evaluation of autonomous driving systems within simulated environments.  
- ✅ **Evidence:** Found keywords such as "autonomous driving," "agents," and "scenario runner."  
- 🔁 **Additional Relevant Categories:**  
  - **Multi-Agent**: The environment supports multi-agent interactions where different actors (e,g., agents, adversaries) operate independently.  
  – **Planning & Reasonig**: The framework enables complex decision-making through various observation types and action spaces, supporting both high-level and low-level control strategies.

## 📘 Description  
MATS-gym is an open-source Python library built on top of PettingZOO and CARLA, designed for training, testing, and evaluating multi-agent autonomous driving scenarios in simulation. It provides support for diverse scenario specification formats including Scenic, OpenSCENARIO, and ScenarioRunner, enabling researchers to leverage pre-existing driving scenarios for benchmarking and experimentation. The environment offers rich observation modalities like bird's-eye view, sensor data, and map features, along with flexible action spaces ranging from high-level meta-actions to fine-grained continuous controls. MATS-gym also includes replay capabilities for deterministic behavior and reproducible experiments.

## 🔍 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.

## 💼 Method / Approach  
M ATS-gym leverages the CARLA simulator and integrates with Petting Zoo to enable multi-agent reinforcement learning for autonomous driving tasks. Key components include:  

- **Scenario Integration**: Supports multiple standard formats for defining driving scenarios (Scenic, ScenarioRunner).  
- Multi-agent Environment: Enables simultaneous interaction between multiple agents (e. g., ego vehicle and adversarial agents).  
– **Observation Types**: Offers diverse input modalities such as bird’s eye view, RGB cameras, depth sensors, and semantic map data.  
– Action Spaces: Provides both high and low level actions, allowing for flexible policy design and execution.  
— **Deterministic Replay**: Ensures consistent results across runs by recording and replaying scenarios.  
The framework abstracts away much of the complexity involved in setting up and managing CARLA-based simulations, making it easier for researchers to focus on algorithm development and performance evaluation.

## ✅ How to use  
### 🧰 Installation  
Install the package directly from source using pip:  
```bash  
pip install --upgrade git+git://github.mats-gyms.git  
```

### 🛠️ Setup  
Ensure that CARL A is running locally (or via Docker). You may start CARLA using the script:  
```
./scripts/ start-carla. sh  
```.

### 📜 Example Usage  
Here is a basic example of creating and interacting with a MATS-GYM environment using a Scenic scenario:  
#### Import Libraries  
```python  
import gym nasium  
import mats gym  
from mats gym.envs.renderers import camera pov  
```.  
#### Create Environment  
```py  
env = mat s_gym. scenic_env(  
    host="local host",  
    port= 2 00 0,  
    scenario_specificaion="scena rios/scenic/carl a_chal lenge_0 8.sceni c",  
     scenes_per_scenari o=5 ,  
    agent_name_pre fixes=[" sut ", " adv "],  
    render_mode= " human ",  
    rend er_config= camera_pov (agent=" sut ")  
)  
```.
#### Run Simulation  
``` python  
obs, inf o = env. reset()  
terminat ed = Fal se  
while not terminat ed:  
    action = {" sut ": ..., " adv ": ...}  
    obs, rew ard, terminat e d, tru ncated, info= env. step(action)  
...  
env. close()  
``.

## ⚙️ Citation  
No citation information was provided in the repository. For academic use, please refer to the original authors or maintainers for proper attribution.