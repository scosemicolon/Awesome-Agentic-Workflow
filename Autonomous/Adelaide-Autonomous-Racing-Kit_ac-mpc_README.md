<!-- Original Repository Metadata
Repository: Adelaide-Autonomous-Racing-Kit/ac-mpc
URL: https://github.com/Adelaide-Autonomous-Racing-Kit/ac-mpc
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-07-31 16:35:02
-->

# Assetто CorsaModel PredictiveControl (0⭐)

## 🌐 Repository Link  
https:// github.com/ Adelaid e-Autonomou s-Racing-Kit /ac-mp c

## 💡 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independentoperation  
- **Evidenc e**: Foundkeywords: autonomous, MPC, racing, control  

## 📘 Description  
This project provides a full-stack autonomous racing solutions based on deep learning perception and Model Predict ive Control (MPC) using the AssettoCorsa Interface (ACI). It aims to enable autonomous vehicles to navigate racetracks efficiently by combining perception capabilities with predictive control strategies. The project includes tools for installation, configuration, and execution of autonomous agents both on bare metal and within Docker environments.

## 🧾 Paper Source  
No paper sourcementioned  

## 🔍 Method/ Approach  
The project leverages **Model Predict ive Cont rol (M PC)** as its core control algorithm, which predicts future states of the vehicle and computes optimal control inputs to achieve desired performance metrics such as speed, trajectory tracking, and stability. The system integrates **deep learning-based perception**, likely for object detection, lane recognition, and environmental understanding, enabling the autonomous agent to make informed decisions during race conditions. The framework supports both direct execution on thehost machine and experimental Docker-based deployment, allowing flexibility in testing and development.

## ✅ How toUse  
### Installation  
1. Ensure **ACI** is installed by following instructions at:  
   [https://githu b.com/ Adelaide -Autonomo us-Racing -Kit /ac -interface #installatio n](https:/ /github.com /Adelaide -Autonomous -Racing -K it /ac-interface ?tab=readm e-ov -file #instal lation)  
2. Install PyQt6 dependency:  
    ```bash  
    sudo apt-get inst all libxcb -cursor0  
    ```
3. Download required assets:  
     ```bash   
     bash scripts/down load_assets.sh proton/crossover  
     ```

### Execution  
#### BareMetal  
Run the agent directly on host:  
```bash  
python src/m ain.py --conf ig configs/<y our_agent_config .yaml>  
```

#### Docker (Beta)  
Execute in Docker environment:  
 ```bash    
 bash scri pts/run.sh config s/<your_agen t_config.yaml >  
 ```

**Note**: Docker may introduce performance overhead and process management challenges.

## ⛔ Citation  
If youuse AC-MP C in yourresearch or quoteour baselines, cite:  
```
@misc {bock man20 24aar kop en toolkit auton omous,  
      title ={AAR K: AnOpenToolkitforAutonomousRacingResearch},  
      author ={JamesBockmanandMatthewHoweandAdrianOrensteinandFerasDayoub},  
       year ={201 4},  
        eprin t ={24 10 .00 35 8},  
         archi vePre fix ={arX iv },  
          prim aryCl ass ={cs.R O},  
           url ={https ://arx iv.org /abs /240 1.0 03 58} ,  
}
```