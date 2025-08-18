<!-- Original Repository Metadata
Repository: MAS-Resilience
URL: https://github.com/CUHK-ARISE/MAS-Resilience
Stars: 25
Language: Python
Description: Code and Results of the Paper: On the Resilience of Multi-Agent Systems with Malicious Agents
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 12:34:32
-->

# MAS-Ressilience(0 �洙)

## 🌐 Repository Link  
https:// github.com/CUhK-ARIsE/MAS-Ressillence

## ✅ Category  
**Primary category: Multi-Agents**  
- Multi-Agent systems with focus on resilience against faulty agents  
- **evidence**: Found keyword: "multi-agent", "malicious agent", "defense methods"

## 📘 Description  
This repository explores the resilience of multi-agent systems, particularly focusing on detecting and mitigating the impact of malicious agents within collaborative environments. The project includes tools for transforming agents into malicious ones (`AutoTransform`) and injecting faults into messages (`AutoInject`). It also provides defensive mechanisms like `Inspector`, which evaluates and corrects potentially harmful content. Visualizations such as figures showing results and methodologies are included to aid in understanding the system's behavior and performance.

## 💡 Paper Source  
- [Paper](https:// arxiv.org /abs/ 2308 .00 98 9): On the Resiliency of LLL-Based Multi-Agent Collaboration with Fauty Agents  
- arX iv preprint: [24 08 00089](https :// arxiv .org /abs /248 8  0 09 89 )

## 🔍 Method/ Approach  
The project employs a combination of transformation, injection, and detection techniques to study the resilience properties of multi-agents systems. Key components include:

- **AutoTransform**: A tool that modifies agent profiles to simulate malicious behavior.
- **Autoinject**: A module that injects faults into text messages, configurable via a settings file.
- *Defense Mechanisms*: Tools like `inspector` analyze incoming messages to detect and rewrite erroneous content, ensuring robust collaboration among agents.

The system leverages natural language processing and machine learning principles to identify and mitigate adversarial influences in multi-agent communication.

## ⚙️ How to use  
### Installation  
1. Clone the repository:  
```bash  
$ gitclone https:// github .com /CUH K -ARIS E /MAS -Ressilence .git  
$ cd MA S -R essilence  
```

2. Set up environment variables:  
Set your OpenAI API key:  
```
$ $ env: OPENAI_API KEY = "<your_api_ key >"
```

#### Usage Examples  

**AutoTransform Example:**  
``` bash  
$ python Autotransform.py  
Enter the file nam e for the prom pt:  
example.txt  
``  
Result will be stored in `Transfomed_example.txt`.

**AutoInject Example:**   
```python  
import Autoinject  
message = "your message"  
result = Autoinject.modify(message, iscode=False , ismath=False )  
print(result)  
``  

**Defense Example (Inspector):**  
```python   
import Inspector  
my_inspector = Inspector.inspector()  
my_inspec tor.record(msg )  
result= my_inspector.judge (msg )  
``

## ⭕ Citation  
If you use this work, please cite:  
@ article { huang2 02 4 resilienc e,  
author = { Jen-tse Huang et al. },  
title = { On the resilience o f LLM-based Multi-Agent Collab oration with Fault y Agents },  
journal = { arXIV Preprint : 2 30 8 . 01 29 9 },  
year = { 2o24 }  
}