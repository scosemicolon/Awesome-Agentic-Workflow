<!-- Original Repository Metadata
Repository: ChatSim
URL: https://github.com/yifanlu0227/ChatSim
Stars: 398
Language: Python
Description: [CVPR2024 Highlight] Editable Scene Simulation for Autonomous Driving via LLM-Agent Collaboration
Primary Category: Autonomous
All Categories: Autonomous, Hybrid, Planning & Reasoning
Summarized on: 2025-07-31 22:57:56
-->

# ChatSIM (0⭐)

## 🌐 Repository Link  
https:// github.com/yifa lu02 27 /ChatSim  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems designed for self-operation without human intervention  
- **Key evidence**: Found keyword "Autonomous" in title and description  
- Additional relevant categories: Hybrid,Planning & Reasonin g  

## ✍️ Description  
ChatSim is an editable scene simulation framework for autonomous driving, leveraging large language model (LLM)-agent collaboration. It enables realistic scene generation and interaction, supporting both background and foreground rendering techniques. The project includes features like 3-D Gaussian S platting and McNeR F for efficient and high-quality rendering. Visualizations and videos demonstrate its capabilities, highlighting performance improvements in rendering speed.  

## 💡 Paper Source  
- [Arxiv Paper](https ://arxiv .org/abs /24 02 .05 74 6)  
- Project page: [ChatSim Website](https: //yif anlu0 22 7.gith ub.io /Chat Sim /)  
-- Video demonstration: [YouTube Video](https:/ /youtu.be /5x Wz5 YBs E5 M)  

## 🔧 Method/ Approach  
ChatSIM employs a hybrid approach combining **LLM-agent collaboration** with advanced **scene rendering techniques** such as **3-Dimensional Gaussian S platting**, which offers fast rendering speeds and high image quality, and **McNeRf**, which ensures brightness consistency. The system supports multi-process rendering for improved efficiency. It integrates with tools like Blender and provides pre-calibrated poses for ease of use. The framework is designed for autonomous vehicle testing and simulation scenarios requiring dynamic and interactive environments.  

### Rendering Techniques:
- **3DGaussian Spl atting**: Fast rendering (~50x speedup), high PSNR, but may have artifacts under strong perspective changes.
- **Mc NeRF**: Brightness-consistent, suitable for exposure-time encoding.

### System Requirements:
- Operating System: Ubuntu ≥ 2 0. 04
- Python ≥ 3 .8
-PyTorch ≥ 1 .13 
-CUDA ≥  1  2 .1
-Optional: COLMAP/Metashape, OpenAI/NVIDIA APIs

## 💻 How toUse  
### Installation Steps:
1. Clone the repository recursively:
   ```bash
   git clone https: //github.com /yifanal u0217 /Chatsim .git -- recursive
   ```
2. Set up the conda environment:
   ```
   conda create - n chatsim pyth on=3 .9 git lfs
   con da activate chats im
   ```

### Background Rendering Engine Installation:
Choose between **McN eRF** or **3 D Gaussian Slat ting** based on desired trade-offs between speed and quality.

#### For 3 D Gaus sian Splat ting:
```bash 
pip instal l torch ==1 . 14 .0 +cu1 21 torchvision ==0 .15 .0+ cu121 torchaudi o ==0.2. 1 -- extra -index-url https: / /download .pyt orch.org /whl /cu12 1
pip inst all - r requiremen ts.txt
imag eio_down load_bin freeima ge
cd chat sim/back ground/gau ssian -spl att ing/
pip inst al l submod ules/simp le-k nn
``

#### For McNe RF:
Follow detailed steps including downloading pre- compiled LibT orch, setting up cmake, and compiling the code.

### Inpainti ng Tools:
Installation instructions are included in the README for additional functionality.

## 📘 Citation  
No citation information was explicitly provided in the repository. Users are encouraged to reference the associated [ArXiv paper](https:///arxiv/org/abs//24/02/05/74/6) for academic attribution.