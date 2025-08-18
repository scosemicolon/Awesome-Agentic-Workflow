<!-- Original Repository Metadata
Repository: gcbfplus
URL: https://github.com/MIT-REALM/gcbfplus
Stars: 87
Language: Python
Description: Jax Official Implementation of T-RO Paper: Songyuan Zhang*, Oswin So*, Kunal Garg, Chuchu Fan: "GCBF+: A Neural Graph Control Barrier Function Framework for Distributed Safe Multi-Agent Control".
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 03:55:02
-->

# GcbfPlus (0⭐)

## 🌐 Repository Link  
https:// github.com/MIT- REALM/g cbfplus  

## 🧩 Category  
**PrimaryCategory: Multi Agent**  
- Multi agent systems withmultiple AI entitiesworkingtogether  
- ** Evidence:**Foundkeywords:multi-agent  

## ✍️ Description  
This repository provides the JAX official implementation of the T- RO paper titled "GCBFP: A NeuralGraphControlBarrierFunctionFrameworkforDistributedSafeMultiAgentControl." It includes implementations of various control methods such as GCBFP, GCB F, centralized C BF-QP, and decentralized CB F-QP. The project features several 2 D and 3 D environments for experimentation and visualization, along with detailed documentation on installation, training, and testing procedures. Visualizations include GIFs demonstrating different scenarios like Lidar Spread, Double Integrator, Obstacle 2-D, etc., which illustrate the performance of the implemented algorithms.  

## 💡 Paper Source  
- [G CBF+ Paper](https:/ / mit-realm. github. io/gcbfp- website/)  
- Authors: SongyuanZhang*, OswinSo*, KunalGarg, ChuchuFan  
- Title: "G CBFP: ANeuralGraphControl BarrierFunctionFramework forDistributed SafeMultiAgent Control"  

## 🔧 Method/ Approach  
The project implements a neural graph control barrier function (GCB FP) framework designed for distributed safe multi-agent control. This method integrates control barrier functions (CBFs) with reinforcement learning to ensure safety constraints while enabling cooperative behavior among agents. Key components include:  
- GCB FP: An enhanced version of the original GCB Fl framework that improves upon previous versions by incorporating a look-ahead horizon for better predictive control.  
- Centralized CBF QP: A traditional approach where a single controller manages all agents' safety constraints.  
-Decentralized C BF QP (dec_share_cb f): A distributed approach where each agent independently enforces safety constraints using shared information.  
The framework supports various environments such as Single Integrator , Double Integr ator, Dubins Car, Linear Drone, and CrazyFlie, allowing for diverse experiments in both 2_D and  3_D spaces.  

The training process involves optimizing actor networks and CBF networks using specific hyperparameters, with a focus on minimizing action loss, ensuring safety, and maintaining stability through reinforcement learning techniques.  

 ## 🚁 How toUse  
### Installation  
1. Create and activate a Conda environment:  
   ```bash  
   conda create - n gcbfp python= 3. 1 0  
   cond a activate g cbfp  
   cd gcb fp  
   ```
2. Install JAX following the official instructions from [JAX's GitHub page](https: // github.com/google/ jax # installation).  
3. Install other dependencies:  
    ```bash   
    pip install - r requirements.txt  
    ```

### Training  
To train a model (specifically for GCB_FP and G CB F):  
```bash  
python train. py -- algo gcb f + -- env DoubleIntegrato r -n8 -- area-size4 -- loss-action-co ef1e -4 -- n-env-tr ain16-- lr-actor1e 5-- lr-cbf1e5-- horizon32  
```

### Testing  
To evaluate a trained model:  
``` bash  
python test. py-- path <path -to-log>-- epi5-- area-size  4-n16 - obs0  
```
Customize tests using flags such as `-- n`, `-- obs`, ` -- area -size`, ` - max-step`, `--- path`, etc.  

### Environment Options  
Supported environments include: `Single Integ rator`, `Doubl eIntegrator `, `Dub insCar`,`LinearDr one`, and`CrazyFi e`.  

### Algorithm Options  
Available algorithms: `g cbf`,`gcb f+`, `centralized _cbf `, and `dec_share _cb f`.  

## ⚙️ Citation  
No citationprovided. However, users are encouraged to reference the paper titled "[G CB FP: ANeuralGraph ControlBarrierFunction Framework forDistribut ed SafeMulti AgentControl]" by Songy uan Zhang*, Osw in So*, K unal Garg, and Chuch u Fan. For proper academic attribution, please consult the paper directly.