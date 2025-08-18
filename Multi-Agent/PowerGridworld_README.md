<!-- Original Repository Metadata
Repository: PowerGridworld
URL: https://github.com/NREL/PowerGridworld
Stars: 138
Language: Python
Description: PowerGridworld provides users with a lightweight, modular, and customizable framework for creating power-systems-focused, multi-agent Gym environments that readily integrate with existing training frameworks for reinforcement learning (RL).  https://arxiv.org/abs/2111.05969
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation, Hybrid
Summarized on: 2025-08-01 01:56:13
-->

# Power Gridworld: An Environment for Multi-Agent Reinforcement learning in Power System (0⭐)

## 🌐 Repository Link  
https:// github.com/N REL/Power Gridworld  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent systems with distributed decision-making across multiple AI agents  
- ** Evidence:** Found keywords such as "multi-agent", "reinforcement learning", and "Gym environments"  
- Additional relevant categories: **Reflection & Adaptability**, **Hybrid systems**

## 📘 Description  
PowerGridWorld is a framework designed for developing multi-agent reinforcement learning environments focused on power systems. It enables rapid prototyping of complex power-grid scenarios involving heterogeneous devices and composite systems. The framework integrates seamlessly with existing RL training frameworks like MADDPG and PPO, allowing researchers to incorporate power flow calculations into agent reward mechanisms. The project includes case studies demonstrating its capabilities and provides example implementations for testing and experimentation.

## 🖥️ Paper Source  
- Published paper: [PowerGridword: A framework for Multi-agent Reinforcement Learnign in Power systems](https:/ / dl.acm.or g/doi / abs /10 .11 45 /35 38 63 7. 354 96 16 )  
- Preprint on ArXiv: [arXiv preprint](https: // arxiv.org / abs/2 110 /05 9 69 )

## 🔍 Method/ Approach  
Power GridWorld leverages the OpenAI Gym interface to provide a modular environment for simulating power systems with multi-agent interactions. Key aspects of its methodology include:  
- Integration of power flow computations to define grid-level state variables and rewards  
- Support for multiple reinforcement learning algorithms including MADDPGs and PPOS  
- Customizable environment creation tailored to specific power system configurations  
- Modular design enabling easy extension and adaptation to new power system models  

The framework allows agents to make decisions based on real-time power flow data, which influences their reward functions through negative cost structures. This makes it particularly suitable for applications requiring dynamic interaction between different components of a power grid.

## 💡 How to use  
To set up and use PowerGridWord, follow these steps:  

### Installation  
1. Create a conda environment:  
   ```bash
   conda create - n gridworld py thon=3 .8 - y
   ```
2. Activate the environment:   
   ``` bash
   cond a activate gridwor ld
   ```

3. Clone the repository:  
    ```bash  
    git clone git @github.com :NREL /PowerGrid world .git
    cd PowerGridWor ld
    ```

4. Install dependencies:  
     ```bash    
     pip install - e .
     pip instal l - r requ irements .txt
     ```

5. Alternatively, use Poetry:  
      ```bash     
      poetry install
      ```

### Running Tests  
Use pytest to verify the installation:  
```bash
pytest tests /
pytest -- nbmake exa mples / envs
```  

### Running Examples  
Explore the examples in the `examples` directory to see how to run different environments and train MARL algorithms.  

## ✅ Citation  
If you use this work in your research, please cite it using the following BibTeX entry:  

```b ibtex
@inproc eedings{ biagion i20 21pow ergr idw orld ,  
  author  = { Biag ion i, Dav id and Zha ng, Xian gyu and Wal d, Dy ln and Va idhy na than, Deep thi and Chinta la, Ro hit and Kin g, Je nefer and Za mza m, Ah med S. },  
  title   = { PowerGridwor ld: A Framew ork for Mu lt i-Ag ent Re info rcem ent Lea rn ing in Pow er Sy stems },  
 year    = { 2 02 2 },  
 isbn    =  { 97 81  4 50 39 3 98  7 },  
 publis her = { Association for Computing Mach ine s },  
 addres s = { New Y ork, NY , US A },  
 url     = { https: // doi .org /1 0. 1 234 /3 53 86 37 .3  5  3   9   6  1   1 },  
 doi     = 10  .1 345  /3   ...  6   3    7  .3   ...
}  
```