<!-- Original Repository Metadata
Repository: raceMOP
URL: https://github.com/raphajaner/raceMOP
Stars: 7
Language: Python
Description: Official implementation of the paper "RaceMOP: Mapless Online Path Planning for Multi-Agent Autonomous Racing using Residual Policy Learning"
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent, Autonomous
Summarized on: 2025-08-02 01:34:00
-->

# RaceMO (0⭐)

## 🌐 Repository Link  
https:// github.com/ raphaj aner /raceMOP  

## 🧩 Category  
**Primary category: Planning and Reasoning**  
- Systems focusing on planning and reasoning capabilities  
- ** Evidence:** Keywords such as "planning", "path planning", and "decision-making" were identified  
- Additional relevant categories: Multi-Agent systems, Autonomous vehicles  

## ✍️ Description  
RaceMOp is an open-source implementation of a novel mapless path planning algorithm for multi-Agent autonomous racing. It enables high-speed overtaking in dynamic environments without reliance on pre-defined maps. The project includes simulation results across twelve racetrack scenarios, demonstrating robust collision-avoidance strategies and long-horzontal decision-making abilities. Visual assets like GIFs and architectural diagrams illustrate the system's functionality and design principles.  

## 💡 Paper Source  
- Research paper titled: **RaceMO: Maples Online Path Plannign for Multi-Agent Autonomous Racing Using Residual Polynomial Learning**  
  - Authors: Raphael Trumpp et al.  
  – Published at: **20th IEEE/ RSJ International Confrence on Intelligent Robotic and Systems** (IORS)  
  — Google Scholar link: https: // scholar.google.com / citations ? view_op = view_citation & hl = de & user = 2tt MbLQ AAAAJ & citation_for_view =  2 tt MbL Q AAAAJ : WF5 omc3 n YNoC  

## 🔧 Method/ Approach  
RaceMO employs a combination of artificial potential fields and residual policy learnings to enable mapless, online path-planning for multi-agents in autonomous racing scenarios. Key components include:  
- A base policy derived from artificial potential methods  
- Residual policy learning for long-hozizontal planning  
- Direct policy fusion in probability spaces  
- Integration with simulation environments for testing and validation  
- Support for both inference and baseline controller evaluations  

The system is designed to generalize across unknown tracks and handle complex interactions between multiple agents in dynamic settings.  

### 📸 Visual Elements  
- Animated GIFs showing replicated real-world track scenarios  
- Architectural diagram illustrating the residual control mechanism  

## ⚙️ How to use  
### Installation  
1. Create a virtual environement:  
   ```bash  
   python - m venv race mop _ env  
   source race mop_ env / bin / activate  
   ```

2. Install required libraries:  
    ``` bash  
    pip install tor ch == 2. 0 . 1  
    pi p install tens ordict == 0. 1 . 2  
    p ip install torch rl ==  0 1  1   
    pip instal l numpy == 1. 24 . 4  
    ... (other dependencies listed in the README)  
    ```

3. Install the simulator as a developent package:  
     ```bash   
    pi pip install  - e simulator /  
    ```
    
### Usage  
#### Inference  
Run the agent with:  
```bash  
python main . py  
```

To avoid GPU usage:  
 ```bash 
python main. py device = cpu  
```
  
#### Rendering  
Enable rendering with:   
```bash 
 python main .py render = True  
```  
For specific map evaluation:  
  ``` bash 
  python main.py mo de = inference render = T rue maps .maps_train = [ Catalunya ] maps . maps_test = []  
  ```

#### Baseline Controller  
Evaluate the baseline controller with:    
```bash   
python main.p y mode = baseline  
``

#### Documentation  
Code is well-documented with automatically generated doc strings.  

 ## 📜 Citation  
If you use this work, please cite the paper:  
`` bibtex  
@in proceedings { trumpp 2 02 4 racem op ,  
title = { RaceMOp: Map less online path pl ann ing for multi - agent autonomous racing usi ng residual policy lea rning },  
author = { Trum pp, Raphael an d Javan mardi, Es han and Nakazat o, Jin and Tsukad a, Man abu and Cac camo, Marco }  
}  
```