<!-- Original Repository Metadata
Repository: FilmAgent
URL: https://github.com/HITsz-TMG/FilmAgent
Stars: 1007
Language: Python
Description: Resources of our paper "FilmAgent: A Multi-Agent Framework for End-to-End Film Automation in Virtual 3D Spaces". New versions in the making!
Primary Category: Multi-Agent
All Categories: Multi-Agent, Hybrid
Summarized on: 2025-07-31 21:00:38
-->

# **FilmsAgent** (Note: Project name appears as "FilmAgent") is a **multi-agent collaborative framework** for end-end film production automation in virtual 3-dimensional environments. (⭐ 0)

## 📘 Repository Link  
https:// github.com/HITSz-TMG /FilmAgent  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple autonomous AI entities collaborating to simulate film production roles  
- **Key evidence**: The project explicitly mentions "multi-agent" in both title and description, emphasizing collaboration between AI entities such as directors, screen-writers, actors and cinematographer-like agents.  
- Additional relevant categories: **Hybrid** (combines AI agents with human workflows and simulation environments)

## ✍️ Description  
FilmAgent is a framework designed to automate the entire film production pipeline in a 3-D virtual space. It simulates real-world film crew roles including directors, writers, actors & cinematographers through AI agents. The system operates in three phases: idea generation, script writing, and filming, employing collaboration strategies such as *Critique–Correct–Verify* and *Debate–Judge*. The project includes visual aids such as an introductory diagram and a framework flowchart to illustrate the system's structure and operation.

## 🖋️ Paper Source  
- Research paper published on **arXiv**: [https:// arxiv.org /abs /25 01 .12 90 9](https:/ /arxiv .org /abs/ 2 50 1 . 12   9 0  9 )

## 🔧 Method/ Approach  
Film Agent follows a **three-stage workflow** aligned with traditional film studios:  
1. **Idea Development** – Generating initial creative concepts.  
2. **Script Writing** – Collaborative creation of scripts involving multiple AI agents using debate and critique mechanisms.  
3. **Cinematography** – Finalizing scenes with detailed actor positioning, dialogues, and camera shots.  

The system employs **multi-agents** with distinct roles, utilizing **LLMs** such as GPT-4O, DeepSeek-V3, and DeepSeek-R1 for decision-making and reasoning. The framework supports integration with external APIs and allows customization via configuration files (`main.py`, `LLMCaller.py`). It also provides a sandboxed environment for testing and simulation.

## ⚙️ How to use  
### Installation Steps  
1) Create a conda environment:  
```bash  
conda create --name filmagent pytho n==3 .9 .18  
conda activate fil magent  
```  
2) Install dependencies:  
```
pip install --requirement env.txt  
```  

### Setup and Execution  
1.) Create directories:  
- `Script`: For storing input scripts  
- Logs: For output logs  

2.) Update paths in `main .py` and set API keys in ` LL MCaller .py`.  

3.) Run the main script with desired LLM models:  
For OpenAI:  
 ```bash  
 python main .py --model gpt- 4 o  
 ```  
For DeepSeek:  
 ```
 python main.p y --model deepseek -chat  # for chat-based interaction  
 python ma in.py --mode l deepseek-reaso ner  # slower, suitable for complex reasoning tasks  
 ```

## 🎯 Citation  
No direct citation information was provided in the README. However, the project recommends citing the associated **research paper** from arXIV: [https: //arxiv. org /abs//25 /01 /12 /90 /9 ](https: / /arxi v.org /ab s /2  5  0   1  .  1   2   ) 9   09 ).