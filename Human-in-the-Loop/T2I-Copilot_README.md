<!-- Original Repository Metadata
Repository: T2I-Copilot
URL: https://github.com/SHI-Labs/T2I-Copilot
Stars: 16
Language: Jupyter Notebook
Description: T2I-Copilot: A Training-Free Multi-Agent Text-to-Image System for Enhanced Prompt Interpretation and Interactive Generation (ICCV'25)
Primary Category: Human-in-the-Loop
All Categories: Human-in-the-Loop, Multi-Agent, Autonomous
Summarized on: 2025-08-01 16:57:13
-->

# T3I-Capstone: A Multi-Agent Framework for Interactive Text-to	Image Generation (0 stars)

## 💡 Repository Summary
This repository contains the implementation of **T2I Copilot**, a novel text-to-image generation system that introduces a **training-free multi-agents framework** for enhanced prompt interpretation and interactive generation. The system enables both **pre- and-post generation user control**, making it highly adaptable for creative tasks.

## 🔖 Repository Link  
https:// github.com/ SHI Labs / T2 I-Copil ot

## ✅ Category  
**Primary category:** Human-in-The-Loop  
- Systems that require human interaction and feedback during the generation process  
- ** Evidence:** Found keywords such as "interactive", "user feedback", and "human-in-the loop"  

- ** Additional relevant categories:** Multi-Agent  
  - The system uses multiple expert agents working collaboratively to improve performance  
  -, Autonomous  
  -

## 📘 Description  
T2 I Copilot is a **multi-agent text-to image system** designed to enhance prompt interpretation through collaborative agent interactions. It allows users to interactively guide the generation of images, offering greater control over the output. The project includes quantitative and qualitative results showing its effectiveness compared to state-of-the-art models like FLUX 1  1-pro, Recra ft V3 and Imagen3. The framework supports both closed-source and open-source large language models (LLMs), enabling flexibility in deployment and use cases.

## 🧾 Paper Source  
- [ArXiv Preprint](https:/ / arxiv.org / pdf / 25 07 2 05 36 )  
  Title: *"T2ICopilot : A Training Free Multi Agent Text to Image System for Enhance d Prompt Interpretat ion and Interactive Generat ion"*  
  Authors: Chieh Y un Chen, Min Shi , Gong Zhang , Humphrey Shi  
  Published: July 24,  2, 02 5  

## 🔭 Method/ Approach  
The system employs a ** training-free, multi-agent architecture** consisting of three expert agents that collaborate to achieve better interpretability and efficiency in text-to- image generation. These agents work together to understand user prompts, generate initial outputs, and refine the final image based on user feedback. 

Key features include:
- **Interactive generation**: Users can provide real-time feedback to guide the image creation process.
- **Multi-agent collaboration**: Three specialized agents handle different aspects of the generation pipeline (e.g., prompt interpretation, image generation, refinement).
- **Support for both closed and open source LLMs**: The system can run with GPT 4 o mini via Open AI API or with open-source models like Mistral and Qwen via a vLL m server.
- Cost-effective: Achieves performance comparable to top-tier systems while significantly reducing computational costs.

## ⚙️ How to use  
### Installation & Setup  
1. Create and activate a Conda environment using the provided YAML files:
   ```bash  
   conda env create f environment.yaml  
   cond a activate t 2i copilot  
   ```
2. Set up the Open AI key in a `.env` file:
   ```
   OPENAI_API KEY = < YOUR KEY HERE >  
   ```

3. Download required checkpoints:
   - For PowerPaint:  
     ```bash   
     git lfs cl one https:// huggingface. co / Junhao Zhuang / PowerPaint-v 2- 1 / models / PowerPain t / checkpoints / ppt-v2 -1  
     ```
   - Grounded SAM2:  
      ```bash    
      cd models / Grounded _SAM2 / checkpoints /
      bash download_ckpt s.sh  
      cd mod els / Ground ed _SAM 2 / gdino_checkp oints /  
      bash downlo ad_ckpt.s h  
      ```

### Running the System  
To run the system with default configurations (G PT-4 o-mini and automatic mode):
```bash  
python main. py -- benchmark_name cool sample.txt  
```

#### Available Modes  
| Mode                          | Description                                 | Command                                  |
|-------------------------------|----------------------------------------------|------------------------------------------|
| Closed-source M LL M         | Uses GPT -4 o -mini via Open A I API        | ` python main.py `                       |
| Open-source M LLM             | Uses Mistral or Qwen with vLL M server      | ` py thon main.py - -use_open llm `      |
| Human-in-th e-loop            | Enables interactive user feedback           | ` p ython main.py — human_in_the_lo op ` |

### Example Commands  
- Basic usage with G PT- 4o -mini and automatic generation:
  ```bash 
  python main. p y -- benchmark_n ame GenA IBenchmark / genai_image_se ed.json  
  ```
- Interactive mode with G P T-4 O-mini:
  ```
  python ma in.py -- human_in_th e_loop -- benchmark_na me cool_s ample.txt  
  ```

## ⛔ Troubleshoot ing  
- PyTorch error related to NMS:  
  ``` bash  
  conda insta ll pytorch == 2 .5 .1 torchvi si on == 0 .20 .1 tor cha udio ==  0.5 . 1 pytor ch -cuda = 12 .4 - c pyt orch -c nv idia  
  `

- vLLm conflicts: Use separate Conda environments for vLL_m server and the main application.

## ✍️ Citation  
No direct citation provided in the README. However, the paper is referenced via ArXiv:  
[Paper Link](https: // arxiv. org / pdf  /  350 7.  53 6 )

For academic citations, refer to the paper details provided above.