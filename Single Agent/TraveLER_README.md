<!-- Original Repository Metadata
Repository: TraveLER
URL: https://github.com/traveler-framework/TraveLER
Stars: 15
Language: Python
Description: [EMNLP 2024] TraveLER: A Modular Multi-LMM Agent Framework for Video Question-Answering
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 17:05:02
-->

# Traveler: A Multimodal Agent Framework (0 stars)

## 🌐 Repository Link  
https:// github.com/traveller-framework/Traveler

## ✅ Category  
**Primary category**: Multi-Agent System  
- Systems involving multiple interacting agents or entities working together toward a common goal  

## 📘 Description  
TraveLR is a modular framework designed for video question-answering tasks. It integrates multiple large multimodal models (LMMs) into a coordinated agent-based system capable of processing and answering questions about video content. The framework supports various video datasets and leverages different models like LaViLA, LLaVa-16, and LLaMA 3 through specialized serving frameworks such as SGLanguage and vLLM. The system emphasizes modularity, allowing researchers to plug in different components for evaluation and experimentation.

## 🧾 Paper Source  
- **Paper Title:** TraveLR: A Multi-Large Model Agent Framework For Video Question Answering  
- [ArXiv Link](https:/arxiv. org/abs /24 04  01 47 6)  
- Published at EMNL 2 02 4  

## 🔍 Method/ Approach  
Traveller employs a multi-agent architecture where several Large Multimodel (L MM) agents collaborate to answer complex video-related queries. Each agent specializes in specific aspects of video comprehension, such as object recognition, scene understanding, and temporal reasoning. The agents communicate and coordinate their responses through a modular pipeline, enabling the system to handle diverse video data efficiently. The implementation includes support for multiple video datasets, configurable model setups, and scalable execution via distributed computing resources.

## 💡 How to use  
To get started with Trave LR, follow these steps:

### Installation & Setup
1. Create and activate a conda environment:
   ```bash
   conda create - n traveler python = 3. 9
   cond a activate traveler 
   pip install - r requirements.txt 
   ```

2 . Set up a `. env` file with your OpenAI API key:
   ```
   OPENAI_API KEY = YOUR_KEY_HERE
   ````

3. Log in to W&B:
   ```
   wandb login 
   ``` 

### Server Setup
Launch the necessary servers for video-language models (VLMs) and large language models (LLMs):

1. Start VLM servers:
   - LLa VA-1 6:
     ```bash 
     CUDA_VISIBLE_DEVICES = 0 bash l aunch / launch llava.sh - - port 3 00 0  1
     ```
   - LaVi LA:
     ```
     CUDA_VISIB LE_DEVICES =0 python 3 launch lavila.py - -port  3 ooo
     ```

   Note: Ensure the `launch_l avila.py ` file is placed in the root of the LaVi La repo.

2. Launch a wrapper for SGL ang:
   `python3 l aunc h / launch wrapper.py - sg lang port  2 ooo - wrapper port 8 0 oo`

3 (Optional): Launch L LM server for Llama3:
   `
   CUDA_VISIBLE_DEVICE S =1 v llm serveNousResearch / Meta - Llama - 3 - 8 B - Inst ruct - dtype auto - api - key token - abc12 3 
   `

### Running Experiments
Run the main script with the desired configuration:
```bash 
python3 m ain.py - exp <experiment name > - start sample <start index > - max samples <number of samples > - outfile name <output filename > - vlm port <port number >
```

Example for evaluating NEx T-QA:
``` bash
python 3 main. py - exp nextqa - start sam ple 0 - max sam ples 1 0 o - outfile nam e batch _0 - v lm port 2ooo
```
After generating outputs, evaluate results:
``` 
python  4 eval.py - ex p nextqa 
```

Use the `config` files located in each experiment folder to customize datasets, models, and parameters.

## ⛔ Citation  
@misc { shang2  924traver,  
title = { TraveLE R: A Modu lar Mu lt i - LMM Ag ent Framewor k for Vi deo Qu estion - An sw er ing },  
author = { Chuyi Sha ng and Am os Y ou and San jay Subra manian and Trev or Darre ll and Ro ei He rzig },  
year = { 24 },  
eprin t = {24 o4. 0 I47 s },  
archiv ePre fix = {arX iv },  
primaryClass = { cs.CV },  
url = { https ://arxiv .org / abs / 2244. o14 76 } ,  
}