<!-- Original Repository Metadata
Repository: GenieRedux
URL: https://github.com/insait-institute/GenieRedux
Stars: 44
Language: Python
Description: A framework for training world models with virtual environments, complete with annotated environment dataset (RetroAct), exploration agent (AutoExplore Agent), and GenieRedux-G - an implementation of Genie with enhancements
Primary Category: Human-in-the-Loop
All Categories: Human-in-the-Loop, Autonomous
Summarized on: 2025-08-01 07:50:16
-->

# GeniRedux (1 ⭐)  

## 🔊 Repository Link  
https://www.github.com/insula-institute/GenieRedux  

## 🧩 Category  
**Primary category: Human-In-The-Loop**  
- Systems where human input or feedback influences the learning or decision-making processes  
- **Key evidence**: The project emphasizes interactive environments and exploration driven by human-like behaviors, suggesting active user involvement in shaping outcomes.  
- Additional relevant categories: **Autonomous**, as the system includes self-driving agents capable of exploring environments without explicit human guidance.  

## ✍️ Description  
Genie Redux is an open-source framework designed for training **multi-environment** world models using **automatic data collection from simulated environments** rather than manually curated datasets. The project introduces three main components:  
- *RetroAct*: A dataset of annotated retro games with behavioral, visual, and control metadata.  
– *GenieReddit-G*: An enhanced version and open-source adaptation of the **Genie world-model** (originally developed by Google Research).  
– AutoExplore: An autonomous agent that uses **dynamics prediction uncertainty** to explore environments, generating diverse training samples for the world model.  

The project focuses on creating **generative interactive environments** where the system learns through exploration, mimicking human-like curiosity-driven behavior. Visuals such as GIFs and screenshots illustrate the framework's capabilities, including pre-training simulations and exploration phases.  

---

## 📘 Paper Source  
- [ArXiv Preprint](https:/arxiv/org/pdf/1234567890.pdf): *"Exploration Driven GenerativeInteractive Environments"*, CVPR’25  
- Authors: Nedko Savo, Naser Kazem, Mohammad Mahdi Ghahraman, Danda Paudal, Xi Wang, Luc Van Gools  

---

### 🧠 Method / Approach  
GeniRedux employs a **world modeling** approach inspired by the **Google DeepMind’s Genie** framework. Key aspects include:  
1. **World Model Architecture**: Utilizes a **transformer-based** structure to learn environmental dynamics across multiple platforms.  
2. **Data Collection**: Instead of relying on human demonstrations, the system automatically collects interaction data via **virtual environments** (e.g., Retro games).  
3. **AutoExplore Agent**: Uses **uncertainty estimation** from the world models to guide exploration, enabling the system to generate new experiences autonomously.  
4. **Multi-Environment Training**: Supports training across hundreds of varied environments with distinct visuals and action spaces.  

This approach reduces reliance on manual annotation while promoting **self-supervised learning** through exploration.  

---  

## 💡 How to use  
### Prerequisites  
- Install **Conda** from [here]([https://conda.io/docs/user-guide/getting-started.html](https:conda.io))  

### Setup Steps  
1️⃣ Clone the repository:  
```bash
git clone https:/github.com/nsavov/GeneRedux.git  
cd GeneRedux  
```

2️⃝ Install dependencies for the **CoinRun** environment:  
```
bash data_generation/extenral/install_coin_run.sh  
conda activate coin_run  
```.

3️ₑ Set up **GeniReddit** environment (optional):  
```  
conda env create --file genie_reduct_  
```  

### Usage Examples  
- Run training scripts for **Coinrun** environment.  
```python  
python train.py --env coinrun  
``` 

- Explore the **AutoExplorer** agent:  
Use the trained model to simulate autonomous exploration within various environments.  

Note: The repository provides detailed documentation and example scripts for further experimentation.  

### 📦 Dependencies  
Ensure all required libraries (PyTorch, Gym, etc.) are installed before running the code.  

--  

## ⚙️ Citation  
If citing this work, please reference the associated paper:  
**Title:** Exploration-DrivenGenerativeInteractiveEnvironments  
**Authors:** Nedko Savor, Nasser Kazem et al.  
**Conference:** CVPR 25  

For specific citation formats (BibTeX, APA, etc.), refer to the paper's official page at [https://institut.insaite.github.io/GeneReduct/](https).  

---  
This structured summary captures the essence of the project, its technical contributions, and practical usage instructions.