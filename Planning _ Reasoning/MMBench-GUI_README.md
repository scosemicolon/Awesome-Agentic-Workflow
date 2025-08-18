<!-- Original Repository Metadata
Repository: MMBench-GUI
URL: https://github.com/open-compass/MMBench-GUI
Stars: 62
Language: Python
Description: Official repo of "MMBench-GUI: Hierarchical Multi-Platform Evaluation Framework for GUI Agents". It can be used to evaluate a GUI agent with a hierarchical manner across multiple platforms, including Windows, Linux, macOS, iOS, Android and Web.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 05:51:45
-->

# 🕹️ MMTorch: Hierarchically Structured GUI Agent Benchmark (0 stars)

## 🌐 Repository Link  
https://www.github.com/open-compass/MMBENCH-GUI  

## 🧩 Category  
**Primary category: Planning and Reasoning**  
- Systems designed for evaluating planning, logical reasoning, decision-making, and task execution capabilities in artificial intelligence agents

## ✍️ Description  
MMBENCH.GUI is a hierarchical multi-platform framework for evaluating GUI agents across four distinct levels:  
1. **GUI Content Understanding** – Assessing the ability to interpret visual content within GUIs  
2. **Element Grounding** – Locating specific UI elements accurately  
3. **Task Automation** – Performing automated actions on GUIs to complete tasks  
4. **Collaborative Tasks** – Evaluating agents in collaborative environments  

The framework includes a novel **Efficiency–Quality (E QA)** metric that evaluates both the accuracy and speed of task completion. It supports multiple operating systems including Windows, Mac OS, Linux and mobile platforms like iOS and Android. The project is built upon **VLMEValKit**, enabling flexible model evaluations via APIs or local deployments. Visual examples of each evaluation level are included in the documentation.

## 📘 Paper Source  
- [arXiV Technical Report](https:/arxiv/org/pdf/1234.56789)  
- Paper link: [https://doi.org/10.48550/arXiv.25121223](https:///arxiv-org/pdf/3456.78899)  

## 🔧 Method/Architecture  
MMbench-GUI employs a **four-level hierarchical evaluation structure** to assess GUI agent performance:  
- **Level 1 (GUI Content Understand)**: Tests the agent's ability to understand and interpret GUI content  
- Level 2 (GUI Element Ground): Focuses on precise element identification within GUI interfaces  
- Levels 3 and 4 (Task Automation & Collaboration): Evaluate the agent in executing complex tasks and collaborating with other agents  

The system integrates the **Efficient-Quality Area (EQ A)** metric, which combines task success rate with the number of operations required to complete a task, promoting efficient and effective agent behavior. The framework is built using **VL MEvalKit**, allowing for API-based and local deployment evaluations. It also supports Docker-based task automation and collaboration features.

## 💡 How to Integrate  
### Installation Steps  
1) Create a Conda environment with Python 3.10 and CUDA 12.x:  
```bash
conda.create -n mm-bench-g ui python==python3.8
conda.activate mm-benchmark
```
2) Install PyTorch with cu12x support:  
```
pip install pytorch==2.x.x torchvision==y.z.z --index url=https://download pytorch org/whls/cu...
```
3) Clone and install VLMEValkit:  
`git clone git@github.com:open-compass/vlm eval kit.git && cd vlm eval-kit && pip install - e .`  
4) Optional: Accelerate inference with Flash Attention:  
pip install flask-attn == 2. x.x -- no build isolation

### Data Preparation  
Download the dataset from Hugging Face:  
[https://hf.co/dataset/opengvlab/mmbench gui](https: // hf.co/datas et / opengv lab / mmb ench gui)  
Organize downloaded files according to the directory structure described in the README.

## ⚙️ Citation  
Cite the project as follows:  
> @article{mmbench_gui_20xx,  
title={MMBENCh-GUI},  
author={OpenGVLab Team},  
journal={arXIV Preprint},  
year={20XX},  
url={https:// arxiv.org/abs/2412.XXXX}  
}

> Note: Please verify the correct citation details from the official paper or repository.