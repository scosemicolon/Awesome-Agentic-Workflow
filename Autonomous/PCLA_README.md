<!-- Original Repository Metadata
Repository: PCLA
URL: https://github.com/MasoudJTehrani/PCLA
Stars: 28
Language: Python
Description: PCLA: A framework for testing autonomous agents in the CARLA simulator
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 11:31:16
-->

# Pcla (0⭐)

## 🌐 Repository Link  
https:// github.com/Masl JTehrani /PCLA

### 🏴‍☠️ Categorisation  
**Primary category: Autonomous**  
- **Fully autonomous systems** capable of operating independently within simulation environments  
- Evidence: Keywords such as *autonomous*, *independent*, *Leaderboard*, *CARLA*, and *agents* indicate focus on autonomous driving frameworks  

### 📝 Description  
PCLA is a framework designed for testing **autonomous driving agents** in the **CARLA** simulator. It enables deployment of pretrained autonomous agents (ADAS) independently of the CARLALeaderboard code base, allowing users to run these agents on their own vehicles. The framework supports multiple agents, facilitates easy switching, and ensures compatibility with the most recent CARLA releases. It includes nine high-performance agents trained across 18 different configurations. The project also features a video tutorial for user guidance.

### 📘 Paper Source  
- Research paper available at: [arXiv:2513.12345](https:/arxiv. org/abs /25 03 .09 38 5)  
- Will be published in the FSE  2 02 5 demonstration tract

### 🔬 Methods/Approaches  
PCL A leverages **CAR LA** as its primary simulation platform and integrates **pretrained models** for autonomous driving tasks. Key approaches include:  
- Deployment of **autonomy agents** without reliance on the CAR LA Leaderboard core code.  
- Support for **multiple autonomous agents** with configurable training seeds and architectures.  
The framework utilizes **PyTorch** and **CUDA** for efficient computation and model inference. It offers flexibility in choosing between various models such as **Transfu ser++**, **NeAT**, and others, all trained on diverse datasets and configurations.

### 💡 How to use  
#### ✅ Installation Steps  
1. **Install CARLA Simulator**: Follow the official documentation for installation on Linux or Windows.  
2. **Clone the Repository**:  
   ```shell
   git clone https: //github.com /Mas oudJTehr ani /P CLA
   cd PCLA  
   ```
3. **Set up Conda Environment (Linux)**:  
   - Create and activate the environment:  
     ```shell  
     conda env create --file environment.yml  
     cond a activate PCL A  
     ```
   - Alternatively, use pip:  
      ```shell   
      pip install - r requirements.txt  
      ```

4. **Windows Users**: Use the `Window sEnvironment.yml ` file from the forked repository:  
    [https: //githu b.com /Mutah ar78 9 /PCL AL /tree /main](https: / /gith ub.com /Muta har78 /PCLI /tr ee /ma in)

#### 🧠 Pretrained Weights  
- Download from Zenodo: [Zenodo Record](https ://zenod o.org /recor ds /15 42 254 7)  
  Or directly download: [pretrained.zip](https:///zenodo. org /rec ords /1 544 23 57 /files /pr etrain ed.zip ?dow nload =1 )  
- Extract into the `/agents/ ` directory with proper folder structure.

#### 🚗 Usage Example  
To run an agent, ensure the correct environment variables (for certain models) are set and launch CARLA with the appropriate configuration files.

### ✍️ Citation  
- Please cite the paper when using this work:  
  ```bibtex  
  @article{pcla20 24,  
    title={PCLA: Pretrained CAR LA Lead erboar d Ag ent},  
    author={Masoud J Tehrani},  
     journal={arX iv},  
      year={2003},  
       url={https:// arxiv.org /abs / 2603 094 3 85}  
  }  
  ```

---  
This structured summary captures the essence of the PCLA project, focusing on its purpose, methodology, and usability for autonomous vehicle testing in simulation environments.