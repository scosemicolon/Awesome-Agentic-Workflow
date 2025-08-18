<!-- Original Repository Metadata
Repository: SigmaRL
URL: https://github.com/bassamlab/SigmaRL
Stars: 60
Language: Python
Description: SigmaRL: A Sample-Efficient and Generalizable Multi-Agent Reinforcement Learning Framework for Motion Planning
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Planning & Reasoning, Multi-Agent
Summarized on: 2025-08-01 06:07:04
-->

# Sigma RL: A sample-efficient and generalizable multi-agent reinforcement learning framework for motion规划 (0 stars)

## 🌐 Repository Link  
https:// github.com/bas samlab /SigmaRL  

## 🧩 Category  
**Primary category: Multi-Agent**  
- Systems involving multiple autonomous agents interacting within a shared environment  
- **Supporting categories**:  
  - **Planning & Reasonning**: Involves decision-making processes for agents in dynamic environments  
  – **Reflection & Adaptations**: Includes mechanisms for learning and adapting strategies during interaction  

## ✍️ Description  
SigmaRL provides a **sample-efficient and generalizeable multi-agent RL framework** specifically tailored for **motion planning of connected and automated vehicles (CAVS)**. The framework leverages **decentralized MARL** and utilizes **VMAS**, a vectorised differentiable simulation platform, for efficient benchmarking. It supports both **real-world scenarios** (e.g., CPM lab simulations) and **custom maps created via JOSM**. The repository includes several related works such as **CBF-based safety filters**, **Truncated-Taylor CBF**, and **XP-MALR**, which enhance safety and non-stationary handling in multi-agent systems. Visualizations include GIFs demonstrating various scenarios like intersection navigation and on-ramp merging.

## 📘 Paper Source  
The repository cites several **arXIV preprints** and **DOI links** to associated research papers:  
- [arXив:24-08-0464](https:/doi.org/.48.55.20.arXiv24.0.04.64)  
- arXIV:20-09-11-85  
- ArXiv:25.1.89.99  
- ARXIV 25:3.05:14  
- 24:5.5.39.5  

These papers explore topics including **Control Barrier Functions**, **high-order CTFs**, and methods for improving **safety and generalization in multiagent settings**.

## 🔧 Method/ Approach  
Sigma RL employs a **multi-agent reinforcement leaning (MAR L)** framework optimized for **sample efficiency and generalizability** in motion planning tasks. Key components include:  
1. **Decentralized MAR L Architecture**: Agents operate independently yet collaboratively to achieve common goals.  
2. **Vectorized Simulation (VMAS)**: Utilizes VMAS for fast and scalable training of multi-agent policies.  
3. **Safety Mechanisms**: Integrates **control barrier functions (CBF)** and **truncated Taylor CBFS (T TC BF)** to ensure safe navigation under constraints.  
4. **Generalization Capabilities**: Designed to adapt across diverse environments, including custom maps and real-world scenarios.  
5. **Non-Stationarity Handling**: Incorporates **XP-MA R L**, which introduces auxiliary prioritization to manage challenges posed by changing dynamics in multi-agents systems.

## 💡 How to use  
### 🛠️ Install  
To install SigmaRL, follow these steps:  
```bash
pip install -r requirements.txt
```

### 🧪 Training  
Run the training script with the following command:  
```
python train.py --config config.yaml
```
Ensure that `config.yaml` specifies the desired environment, agent configurations, and training parameters.

### 📜 Testing  
For testing, execute:  
`python test.py --load_model path/to/model.pth`

### ✏️ Customize Your Own Map  
Follow the instructions in the `Customize your own maps` section to generate and integrate custom maps using **JOS M**.

### 👨‍💻 Papers  
Refer to the `Papers` section for details on the theoretical foundations and implementation of the techniques included in SigmaRL.

## ⚙️ Citation  
No direct citation information was explicitly provided in the repository. However, the research is referenced through its **arxiv links** and should be cited according to standard academic practices when referencing the associated papers.