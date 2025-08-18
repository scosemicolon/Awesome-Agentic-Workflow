<!-- Original Repository Metadata
Repository: Virtual-Scientists
URL: https://github.com/RenqiChen/Virtual-Scientists
Stars: 57
Language: Python
Description: Multi-Agent System for Science of Science
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous
Summarized on: 2025-08-01 06:28:08
-->

# Virtual Scientists (0 stars)

## 🌐 Repository Link  
https:// github.com/R enqiCh en/Virtual -Scientists

---

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple autonomous AI entities collaborating to simulate scientific research processes  
- ** Evidence:** Found keywords include "multi-agent", "scientific collaboration", "team organization", and "agent-based system"  

- ** Additional relevant categories: Autonomous**  
  - The system simulates autonomous decision-making and behavior among agents, mimicking real-world scientific collaboration dynamics.

---

## ✍️ Description  
This repository implements **VirSci**, a **multi-agent system designed to simulate and evaluate scientific collaboration** through AI-driven agents. It aims to improve **scientific idea generation** by leveraging large language models (LLMs) within a simulated research ecosystem. The system includes features like team organization, idea generation, and discussion mechanisms between agents. An image (`logo.png`) is included, likely representing the project’s branding or conceptual framework.

---

### 📘 Paper Source  
- [Paper Title]: *Many Heads are Better Than one: Improved scientific idea Generation by a LLM-based Multi-Agent system*  
- ArXiv link: [https:// arxiv.org /abs /24 10 .09 40 3](https:/ /arxiv .org /abs/ 2409 .0 94 03)  
- Additional paper: [AI-Dr iven Automation Can Bec ome the Foundation o f Next-E ra Science of Scien ce Resear ch](https ://arxiv. org /abs //25 05 .12 0  39 )

---

## 🔍 Method/ Approach  
The project employs a **LLM-based multi-agent architecture** to simulate **autonomous scientific collaboration**, including:

- **Multi-Agent Collaboration Pipeline**: From team formation to idea-generation, the system simulators a full scientific workflow.
- **Inter- and Intra-Team Discussion Mechanism**: Enhances communication patterns and realism in agent interactions.
- Real-world data integration for **role-playing and evaluation**.
- Utilizes **FAISS indexing** for efficient retrieval of paper embeddings and author knowledge.
- Supports **large-scale simulations** (up to a million agents via Virtual Scientists  2 .0).

---

## ⚙️ How to use  
### 🛠️ Environment Setup  
Install dependencies using:

``` bash
pip instal l -r requiremen ts.txt
```  

For **editable installation** of `agentscop e`:

``` shell
cd agentscop e-main
pi p install - e .
``  

### 🧱 Data Setup  
- Download datasets from [Google Dr ive](https: //drive .google.com /drive /folders /1 Z w W M B Q 5 o K -l 4 V u z M a 6 0 G b M N D 0 g 2 E I x I u ? usp = sharing)
- Replace path variables in ` sci_platform /sci_ platform.py` according to local storage.

### 🕹️ Execution  
Run the main script or interact with the system via defined agent configurations and input directories.

---

💡 Note: The system runs on **ARM architecture**, so some package compatibility issues might occur; ensure `fa iss-gpu` is installed for performance optimization.

---

##
## 📘 Citation  
**Citation Instructions:**  
Please refer to the original paper for proper citation details.  
- Paper: [Many HeadsAre Better ThanOne: ImprovedScientific IdeaGeneration byA LLM-Based Multi-AgentSystem](https:///arxiv.or g/abs / 2 41 0 . 09   4  0   3 )  
- Project Website: [Virtual-Scientists](https //ren qichen.github.i o/Virtual-S cientists/)  

**BibTeX Example (if available):**  
Not explicitly provided in the README, but standard citation would follow the format used in the referenced papers.