<!-- Original Repository Metadata
Repository: MARL-DMFB
URL: https://github.com/jesselasse/MARL-DMFB
Stars: 10
Language: Python
Description: A cooperative multi-agent reinforcement learning framework for droplet routing for droplet routing in DMFB
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-01 21:57:48
-->

# MARl-DMFb (0⭐)

## 🌐 Repository Link  
https:// github.com/jessellasse/MarL-DFMB

## ✅ Category  
**Primary category: Multi-Agents**  
- Multi-Agent Reinforcement Learning (MARL) framework for cooperative decision-making  
- **evidence**: Found keyword: "multi-agent", "cooperative", "droplet routing", "training", "evaluation"  

- **additional relevant categories:** Reflection & Adaption  
- The framework includes evaluation scenarios that simulate degradation conditions ("electrodes degrade"), indicating adaptive behavior under changing environments.

## 📘 Description  
This repository implements a **Multi-Agent Reinforce Learning (MarL)** framework specifically designed for **droplet route planning in Digital Microfluidic Biochips (DMFBs)**. It focuses on cooperative decision making among multiple agents (representing droplets or control units), aiming to optimize routing paths while adapting to environmental changes such as electrode degradation. The framework supports both standard training and evaluation modes, including health mode and degraded electrode simulations.

## 🔍 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.

## 💡 Method / Approach  
The project employs **Multi Agent Reinforcement learning (MAR-L)** techniques to enable cooperation between agents in a dynamic environment. Key aspects include:

- **Training**: Uses `train.py` script with configurations like `--drop_num`, `--fov` to define simulation parameters.
- **Evaluation**: Includes two main modes:
  - **Health Mode**: Evaluates model performance using pre-trained models (`rnn_netParams.pkl`, `vdn_netParams.pik`) without simulated degradation.
  - Degraded Electrode Simulation: Evaluates performance under simulated electrode degradation using `evaDegre.PY`.
- **Model Types**: Utilizes VDN (Ventral-Direct Network) and RNN-based architectures for agent decision-making.
- The implementation likely involves decentralized control strategies where agents make decisions based on local observations and shared global state information.

## ⚙️ How to use  
### Installation & Setup  
- Clone the repository:  
  ```bash
  git clone https:// github .com/jessella se/MAR L-DM FB
  ```
- Ensure Python dependencies are installed (not explicitly listed, so assume standard ML libraries like PyTorch or TensorFlow).

### Training Model  
To train the model for DMFB:
```bash
python3 train.py.dmfb -- drop_num= 4 -- fov=9
```
- Trained models are saved in:  
`data-dmf b/model/v dn/fov 9/ 4d 0b/`

### Evaluation in Health Mode  
Evaluate the model's performance in normal conditions:
``` bash
python evalua te.py dm fb -- drop num=4 chip size=2 0 -- evaluate task=1 00 show
```

### Evaluate with Electrode Degradation  
Simulate degraded electrode conditions:
```
python evadeg re.py dm f b -- evaluate_task=2o -- fov =9 -- drop _num=4
`` `
- Data is stored in: `data-dmb/Dgre Data/1 8by1 6-4 d0b`

### For MED A (Alternative Task)
Replace `dmfb` with `meda` in the above commands:
``` 
python train py meda - - drop_num =4
 ```

### Customization  
Modify hyperparameters and algorithm settings in `common/ arguments.py`.

## 🧾 Citation  
No citation information or academic attribution details were provided in the repository.