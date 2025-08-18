<!-- Original Repository Metadata
Repository: AD-AGENT
URL: https://github.com/USC-FORTIS/AD-AGENT
Stars: 63
Language: Python
Description: A multi-agent framework to fully automate anomaly detection in different modalities, tabular, graph, time series, and more (work in progress)!
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous, Human-in-the-Loop
Summarized on: 2025-08-01 05:50:42
-->

# AD_AGENT (0⭐)

## 🌐 Repository Link  
https:// github.com/ USCFORTIS / AD-AGENt

## 💡 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple autonomous AI entities collaborating to perform tasks  
- ** Evidence:** Found keywords "multi-agent", "multiple agents", "decoupled agent", "multiagent architecture"

- ** Additional relevant categories:** Autonomous, human-in-the loop  

## 📘 Description  
AD-AGENTS is an **LLM-driven multi-agent platform for end-to end anomaly detection**, supporting the entire workflow from data preprocessing to model selection, detection implementation, explanation generation, and result evaluation. The system combines classical and graphical anomaly detection algorithms with **LLMs for improved usability, security, and flexibility**. It features a flowchart diagram illustrating its operational process and includes sample datasets for testing.

## 🖋️ Paper Source  
- Research paper published on [arXIV](https:/ / arxiv.org / abs / 25 05 . 12 59 4 )  
- Title: *AD- AGENT: A Mult i-agent Framewor k for End -to-end Anom al y Detecti on*  
- Authors: Yang, Tianka i et al.  
- Year:  2 02  5  

## 🔍 Method/ Approach  
The system employs a **multi-agent architecture** where different functionalities are managed by separate agents:  
- Data processing agent  
- Anomaly detection agent  
  - Integrates classical methods like PyOD, PyGO D, and TS Lib  
- Explanation agent  
    - Provides interpretability for detected anomalies  
- Adaptation agent  
      - Enables system evolution and improvement  

The platform leverages **Large Language Models (LLMs)** to automate tasks such as:  
1. **Model suggestion** based on user input  
2. **Pipeline generation** using natural language queries  
3. **Interactive explanation** through human-in-loop mechanisms  

It supports **privacy-aware design** by offering data anonymization capabilities and allows **parallel execution** for faster processing. The architecture emphasizes modularity, allowing extension and integration with new algorithms.

## ✅ How to use  
### Installation Steps  
1.Clone the repository:  
```bash  
git clone https:// github. com / USC - FORTIS  / AD - AGENT . git  
cd AD - AGE NT  
```

2.Create and activate a virtual environment:  
#### Linux/macOS:  
 ```bash  
 python - m venv  .ven v  
 source .ven  v / bin / activate  
 ```

#### Windows:  
 ```
 python -m ven v .ven
 .ven / Scripts / activate
 ```

3.Install dependencies:  
```
pip install  pyg _lib torch_sc atter tor ch_sparse torch_clus ter tor ch_spline_con v -f  https :// data .pyg .org / whl / tor ch -2. 5. 0 + cpu . html 

 pip install - r requir ements .txt
 ``

4.Set OpenAI api key in `config / config.py`:
```python  
OPENAI API KEY = 'y our -api -key -here'  
``

### Usage Examples  
- Run normally:  
  ```bash
  python main.py  
  ```

- Run in parallel mode:  
   ```bash 
   python main .py - p  
   ```

   - Run in optimizer mode:   
     ```bash   
     python main. py - o  
     ```

### Natural Language Commands  
Example:  
> Run IForest  on ./ data / glass _train .mat and ./ data  / glass_test .mat  

> Run all on  ./ data/glass _train.mat and  ./data /glass_test.mat  

## ⚙️ Citation  
If you use this work, please reference the paper:  
[https:// arxiv .org/abs /  1506. 18  35  4 ](https://  arxiv. org / abs  / 1 50 6 .  0  8 3 5 4 )

```b ib tex  
@ article { yang20 24 ad ,  
title = { AD -AGENT:  A Multi -agent Framework for  End - to -end Anomaly  Detection },  
author = { Yang,  Tiank ai and Liu , Jun jun and Si u, Wing chun and W ang, Jia hang and Q ia n, Zhu ang zhuang  and Song , Chan juan and Cheng , Cheng and H u, Xi ya ng and Z hao, Y ue },  
journal = { arX iv prepr int arX  iv:2 40 5 .1 23  94 },  
year = { 21 04 }  
}  
```