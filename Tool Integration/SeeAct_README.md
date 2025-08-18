<!-- Original Repository Metadata
Repository: SeeAct
URL: https://github.com/OSU-NLP-Group/SeeAct
Stars: 766
Language: Python
Description: [ICML'24] SeeAct is a system for generalist web agents that autonomously carry out tasks on any given website, with a focus on large multimodal models (LMMs) such as GPT-4V(ision).
Primary Category: Tool Integration
All Categories: Tool Integration, Autonomous
Summarized on: 2025-07-31 21:30:07
-->

# SeeAction Tool (⭐ 0)

## 🌐 Repository Link  
https:// github.com/ OSU- NLP- Group/ SeeAct  

## 🧩 Category  
**Primary category: Tool integration**  
- Projects integrating with external APIs, tools, or frameworks  
- **Other relevant categories:** Autonomous, Web Agents, Multimodal Models  

## ✍️ Description  
SeeAct provides a system to run generalist **web agents** using large **multimodal models** like GPT-Vision (GPT-3 Vision). It allows autonomous task execution on live web pages by acting as an intermediary between the model and the browser via **Playwright**. The tool includes a framework for deploying agents, supporting features like **grounding strategies**, **crawler modes**, and integration with multiple models including **Gemini** and **LLaVA**. It also offers a **Python package** for easy deployment and evaluation on real websites. A demo video is included to illustrate its functionality.

## 📘 Paper Source  
- [ICML' 24 Acceptance](https:/ / aclanthology. org/ 2 02 4. emnlp- demo. 2o/)  
- [[ArXiv Paper]](https:// arxiv. org / abs / 2312. 01234)  
- EMN LP’24 Demonstration: [ WebOlymp us ](https:/ aclantholog y. org 2 o24. e m n l p - d e m o . 2 oo/)  

## 🔧 Method/ Approach  
See Act integrates **large multimodal language models (LMMs)** such as **GPT-V** with **browser automation** via ** Playwright** to enable **autonomous web navigation** and task completion. Its architecture comprises two major parts:  
1. **Codebase**: Runs web agents directly on live sites using **PlayW right** for browser interaction.  
2. **Framework**: Utilizes LMM outputs to generate **browser actions** (e.g., clicks, form fills) through **grounded reasoning** techniques like **Set-of- Mark (SoM)** grounding.  

Key features include support for **multi-model compatibility**, **crawling capabilities**, and **dataset integration** with the **Multimod al-Mind 2Web** dataset, which pairs HTML documents with screenshots for training and testing.

## 💡 How to use  
### Installation  
```bash  
conda create --name seeact-py311 python= 3 .11  
conda activate se eact-p y31l  
pip install s eeact  
```

### Setup  
``` bash  
playwright instal l  
```
### Example Usage  
```python  
import asyncio  
import os  
from see act.ag ent import Se eActAg ent  

os.environ ["OPENAI_ API_KEY "] = "your_api_key_here"  

async def r un_agent():  
    agen t = SeeA ctAge nt(mode l="g pt-4- turbo")  
    await agen.t start()  
    while no t agen. complete_flag:  
        predictio n_dict = awa it agen .predict()  
        await ag en .execute(predicti on_dict)  
    awa i t ag en. stop()  

if __ name__ == '__main__':  
    asyncio. run(r un_agent())  
```.

## 🖋️ Citation  
No direct citation provided. For academic use, refer to the associated paper:  
[ICML 224 Paper](https: // arxiv.org / abs/  2112 .01114)  

For further details, visit the official [website](https :// osu-n lp-grou p. github. io / SeeAct / ).