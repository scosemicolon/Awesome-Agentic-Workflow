<!-- Original Repository Metadata
Repository: cmbagent
URL: https://github.com/CMBAgents/cmbagent
Stars: 132
Language: Python
Description: Multi-agent system for science, powered by ag2
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Single Agent, Multi-Agent
Summarized on: 2025-08-01 02:03:47
-->

# cmb-agent (0 stars)

## 🌐 Repository Link  
https:// github.com/ CMBA gents /cmbagent  

## 🧩 Category  
**Primary Cate gory: Planning and Reasoning**  
- Systems focus ed on planning , reasoning , and logical deci sion-making capabilitie s  
- **Additio nal relev ant cate gories**: Single Age nt, Multi-Age nt  

## ✍️ Description  
cmbagent is a multi-agent system powered by AG2, designed for scientific tasks through a planning and control strategy without human-in-th e-loop. It supports both GUI and terminal execution, integrates with various LLM providers, and includes demo notebooks and Hugging Face Spaces for interactive exploration. The system emphasizes research-readiness and active development.

## 📘 Paper Source  
- [arX iv paper](https ://arxiv .org/abs /25 07 .07 25 )  
- Reference to [W u et al. (2 02 3)] (https : //arxiv.o rg/abs //23 08 .08 15 )

## 🔍 Method/ Approach  
cmbage nt employs a **planning and control** strategy:  
- In the **planni ng phase**, a plan is generated via a dialogue between a plann er and a reviewe r.  
- Once feedback is exhausted, the plan transitions to **contro l**, where sub-tasks ar e assigned to individual agents.  
The system is built on top of **AG2**, which provides the foundational architecture for multi-agent collaboration and reasoning.

## 💡 How to U se  
### Installation  
Install via pip:  
```bash  
python3  -m ven v cmbagent _env  
source cmbag ent_ env /bin /activat e  
pip insta ll cmbagent  
```  
Or for developme nt:  
Clone the repo and install in editable mode:  
```
git clone ht tps://github.c om/CM BAge nts /cmbage n t.git  
cd cmbage nt  
python 3 - m venv c mbagent _en v  
source cm bagent _env /bin/acti vate  
pip instal l -e .  
```  

### Running  
Launch the GUI:  
`cmbagent ru n`  

Run a one-shot task:  
 ```bash  
 python -c  "import cm bagent ; task='Draw two ran dom numbers and g ive me their su m'; resul ts = cmbagent .one_shot(task , age nt='enginee r', enginee r_model='gp t-4 o-min i');"  
 ```  

### Docker  
Build and run:  
 ```
 docker buil d -t cm bag ent .  
 docke r run -d -p 8080:80 8 0 cmbagent   
 ```

## 🖋️ Citation  
- Please star the **AG 2** repo: [https://gith ub.com/ag 2ai /ag2 ]  
- Cite [Wue t al. 2  0 23 ]: [ https://arx iv.org/ abs /23   0   8. 0     81 55 ]  
Use the following reference when citing:  
@article{wu20  2   3,  
title={AG2: A General Architecture for Multi-Agent Reasoning},  
author={Wu, X., et al},  
journal={arXive },  
year={20   }  
}