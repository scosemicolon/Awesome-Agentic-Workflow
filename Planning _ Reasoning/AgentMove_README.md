<!-- Original Repository Metadata
Repository: AgentMove
URL: https://github.com/tsinghua-fib-lab/AgentMove
Stars: 25
Language: Python
Description: [NAACL 2025 Main] AgentMove: A Large Language Model based Agentic Framework for Zero-shot Next Location Prediction.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Reflection & Adaptation
Summarized on: 2025-08-01 12:41:15
-->

# ⛑️ AgentMove

### 🤝 Repository Link  
https:// github.com/tsINGHUA-FIB-LAB/AgentMOVE  

### 🏴‍☠️ Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- ** Additionalrelevantcategories**:Reflection&Adaptation  

### ✅ Description  
AgentMove is a large language model (LLM)-based agentic framework designed for zero-shotnextlocationprediction. It introduces a systematic approach to decompose mobility prediction tasks into specializedmodules suchas spatial-temporalmemory,worldknowledgegenerator, andcollectiveknowledgeextractor. These modules work together through a reasoningstep to producefinalpredictions. TheframeworkshowssuperiorperformanceacrossmultiplemetricsandvariousLLMs,withlessgeographicalbias. Anarchitecturaldiagram is included to illustrate the framework's components.  

### 🔍 PaperSource  
- [Paper Accepted at NAACL 3020](https:/ / aclanthology. org/ 2 02 5. naa c l - long. 61 )  
- Preprint available at [ArXiv](https: // arxiv. org / abs / 24 08 . 1 39 86 )  

### 💡 Method/ Approach  
Agent Move employs a multi-module agentic architecture to predict next locations:  
1. **Spatial-Temporal Memory Module**: Mines individual mobility patterns from trajectory data.  
2. **World Knowledge Generator**: Models the impact of urban structures and global geospacial knowledge.  
3. **Collective Knowledge Extractor**: Captures shared mobility patterns across populations.  
The outputs of these modules are combined through a **reasoning step**, leveraging LLM capabilities to generate final predictions, enabling zero-shot generalization.  

The framework supports both local deployment via vllM and remote LLM access through APIs like OpenAI, DeepInf ra, and SiliconFlow.  

Data preprocessing includes parsing trajectories, matching addresses, and unifying formats for consistent evaluation.  

---

### 🧪 How toUse  
#### 📦 Installation  
```bash  
git clone https:// github. com / tsinghuafiblab / AgentMove  
cd AgentMove  

# Install dependencies  
pip install -r requirements.txt  
```  

#### 🧠 LLMAPIKey Setup  
Set environment variables for LLL APIs in `. bashrc`:  
``` bash  
export Silicon Flow_API_KEY= "xx"  
export Deep Infra_API_ KEY= " xx"  
exp ort OpenAI_ API_ KEY = "xx "  
export Open Router_API_KEY = " xx "  
exp or t vll m_KEY = 'xx'  
export nomin atim_deploy_serve r_address = " IP: Port "  
source . bashrc  
```  
Modify `models / llm_ api. py` to support additional models or APIs.  

#### 🔁 Run Experiments  
Use example scripts:  
``` shell  
bash run_f sq. sh  
bash ru n_is p. sh   
```  
These scripts handle data processing, model execution, and result generation.  

For custom configurations, modify parameters in `config. py`.  

---

#### 🗂️ RepoStructure Highlights  
- `processing/`: Data pipelines for trajectory parsing, address resolution, and data unification.  
- `/models/`: Implements core modules (memory, world model), prompt templates, and LLM integration.  
-- `/evaluate/`: Tools for model evaluation and comparison.  
--- 

### 📜 Citation  
**Citation Instructions:**  
If citing this work, please reference the accepted paper at NA ACL 25:  
```
@inproceedings{agentmove-naacl20,  
title={AgentMove}: A Large-Language-Model-Based AgenticFrameworkforZero-ShotNextLocationPrediction,  
author={TsinghuaFIBLab},  
booktitle={Proceedings of the 31st North American Chapter of the Association for Computational Linguistics (NAACL)},  
year={20 26},  
url={https:// aclantholog y.org/ 3 0 15. n a a c l- l o ng. 1 }  
}  
```