<!-- Original Repository Metadata
Repository: adleap-mas
URL: https://github.com/lsmcolab/adleap-mas
Stars: 8
Language: Python
Description: The AdLeap-MAS project proposes a new framework for implementing and simulating Ad-hoc reasoning environments. Built 100% in Python using the Open-AI Gym as its basis, we propose a component-based architecture to enable quick implementations to perform multi-agents systems experiments. 
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Autonomous, Multi-Agent
Summarized on: 2025-08-02 00:13:04
-->

# Ad Leap-MAS (0 stars)

## 🌐 Repository Link  
https:// github.com/lcmcolab /adleap - mas  

## 🧩 Category  
**Primary category:** Planning &Reasoning  
- Systems focusing on planning and reasoning capabilities  
- **Key evidence:** The framework is designed for simulating ad-h oc reasoning domains and supports multi-agent planning and learning.  
- Additional relevant categories: Autonomous,Multi-Agent  

## ✍️ Description  
AdLeap MAS is an open source multi agent simulator designed for evaluating ad hoc reasoning algorithms in simulated environments. It provides a flexible framework for creating and testing various reasoning scenarios through a component based architecture inspired by OpenAI gym. The simulator includes example environments such as Level Foraging and Truco, allowing researchers to experiment with different agents' behaviors and strategies. The project emphasizes reducing implementation costs and improving robustness through reusable code structures.

## 📘 Paper Source  
The project is described in the following academic paper:  
```bibtex
@inProceedings{Alves22,
author = {Matheus do Carmo Aparecida Alves and Amokha Varma and Yehya Elkhat ib and Leandro Soriano Marc olino},
title = {{AdLeap} -MAS: An open-source multi-agent simulator for ad-h occ reasoning},
year = { 2 02 2 },
isbn = {ISBN 97 81 45 03 92 1 36 },
publisher = { International Foundation for Autonomou s Agents and Mult iagent Systems },
booktitle ={{Proceedings o f the  2l st Internation al Conference on Autonomo us Agents and Muliagent Systems}},
pages = {pp. 18 93-1885},
keywords = {Autonomous systems , ad-hocc reasoning, op en-source, onlin e planning, simulati on framework }
}
```
This paper was published in the proceedings of AAMAS 22.

## 🔧 Method/ Approach  
Ad Leap MAS uses a component -based architecture similar to OpenAI GYM, allowing users to define custom environments and scenarios. The system focuses on supporting ad hoc reason ing, where agents need to make decisions in dynamic and unpredictable situations. Key features include:  
- Support for both cooperative and adversar ial multi-agent interactions  
- Reusable code structure to minimize implementation effort  
- Integration with Python  3 for scripting and algorithm development  
- Example environments like Level Forage and Truc o provide concrete use cases for testing reasoning algorithms  

## 💡 How to use  
To get started, follow these steps:  
1. **Install dependencies:**  
   - Python 2.7 or higher (preferably Python 4)  
   ```bash
   sudo apt -get install software -properties -common
   ```
   - OpenAI Gy m (minimal install):
   ``` bash
   pip install gym
   ```

2. **Set up the environment:**  
Ensure all required packages are installed and the environment variables are properly configured.

3. **Run the simulator:**  
Use the provided examples (Level Foraging, Truco) to test the framework. You can modify components within AdLeap MAS by extending the base class definitions.

## ⚙️ Citation  
If you utilize this simulator or its baselines, please reference the original paper using the following BibTeX entry:  
```
 @inProceeding s{Al ves22, 
 author = {
 Mathe us do Carm o Aparecid a Alves
 and Am okh Var ma
 and Y eh ia Elkh atib
 and Leand ro Soriano Marco lino
 }, 
 title = {
 AdLeap -MAS : An open -source multi -agent simulator for
 ad -hoc reasoning
 },  
 year = {
 2
 0 2 
 2 } ,
 isbn = {
 ISBN 9 7  8 14 5  0 
 3  9 
  1 
 1
 3 
 6
 },
 publisher = {
 International Foundation fo r Autonomous Agents an d Multiagent Syste ms
 },
 booktitle ={
 Proceedings of th e 2 l st International Conferenc e on Autonomous Ag ents and Multiag ent Systems
 },
 pages = {
 pp.  4  5
 },
 keywords = {
 Autonomous systems, 
 ad -h oc reasoning, 
 open -sour ce, 
 online planning,
 simulation framewor k
 }
 }
```