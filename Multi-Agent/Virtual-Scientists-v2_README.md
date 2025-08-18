<!-- Original Repository Metadata
Repository: Virtual-Scientists-v2
URL: https://github.com/RenqiChen/Virtual-Scientists-v2
Stars: 12
Language: Python
Description: Multi-Agent System for Science of Science
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-01 19:45:04
-->

# Vir Sci-v2  (0⭐)

## 🌐 Repository Link  
https:// github.com/R enqiCh en/Virtual -Scientists -v2  

## 🧩 Category  
**Primary category: Multi-Agent**  
- Multi-Agent Systems with multiple autonomous AI agents collaborating to simulate scientific research processes  
- **Other relevant categories:** Reflection & Adaption  

## ✍️ Description  
VirSci-v1 is an advanced platform for simulating large-scale scientific collaboration among AI agents. It extends the original Virtual Scientists project by supporting up to one million agents, enabling complex simulations of collaborative research workflows. The system includes six main stages: collaborator identification, topic selection, idea generation, novelty assessment, abstract creation, and peer review generation. A logo image is included in the repository, though no detailed diagram or visualization is described in the README.

## 📘 Paper Source  
- Research paper published on [arXiv](https:/ /arxiv. org/ abs/2 50 5. 12 03 9)  
- Published date: May 25, 2  02 4  

## 🔧 Method/ Approach  
Vir Sci-v 2 employs a multi-agent architecture that simulates real-world scientific collaboration through a series of well-defined phases:  
1. **Collaborator Selection**: Uses a reinforcement learning-based algorithm (available in the RL-Based branch) to select suitable collaborators.  
2. **Topic Selection**: Agents identify potential research topics based on existing literature and knowledge bases.  
3. **Idea Generation**: Generates novel ideas using natural language processing techniques.  
4. **Novelty Check**: Evaluates the originality of generated ideas against existing publications.  
5. **Abstract Generation**: Composes research abstracts from generated ideas.  
6. **Review Generation**: Simulates peer review processes to evaluate the quality of proposed research.  

The system relies heavily on preprocessed datasets such as the AMiner Computer Science dataset and the Open AcademicGraph dataset, along with FAISS for efficient similarity searches and OLLAMA for deploying large language models like Llama3.  

## ⛑️ How toUse  
### Installation Steps  
1️⃣ Clone the repository:  
```bash
git clone git@github.com:RenqiCheng/Virtual Scientists-v2.git
````

2️⃝ Set up a virtual environment:  
```
con da create -- name virsci pyth on=3 .11  
conda activate v irsc i
``

3️₣ Install dependencies:  
- Install the base multi-agent frame work [CAML E](https: //github.com /camel - ai /camel):  
``` bash
cd camel -master  
pip install – upgrade pip setuptool s  
pip instal l -e .
```

- Install additional libraries:  
 ```bash
 pip install o llama  
 pip install f aiss -gpu  
 ```

4️⁴ Set up OLL AMA:  
Follow these steps to deploy models:  
a. Install OLLAM A:  
 ```
 curl -fs SL https:// ollam a.com /install .sh | sh  
 ``  
b. Start the server:  
 ```
 ./ollama serv e  
 ``   
c. Pull required models:   
 ```
 ./oll ama pul l llama3 . 1  
 ./oll am a pul l ll am a3 . l :70 b  
 ./ol lam a pul  l mxb ai -em bed -large  
 ``    
d. Install Python library:  
 `pip install ol la ma`  

### Data Setup  
- Download datasets from [GoogleDrive](https :// drive .google .com /drive /folders /1 Z wWM B Q5 o K -l4 V uz Ma6 0 Gb M ND 0 g2 EI x I u ? us p = sharing )  
- Place files into designated folders according to the README instructions.  
- Update paths in the file `sci_plat form/sci_platfor m_fast .py` to match your local directory structure.  

### Running the System  
- Adjust configuration parameters in `deploy_config.py`.  
- Customize agent behavior in ` sci_agent.py`.  

## 👨‍💻 Citation  
No direct citation instructions were provided in the documentation. However, the project is referenced in the paper available at:  
[arX iv:2 225.0512.03.9 ](https:// arxiv.org /abs /25 05 .12   0 39)