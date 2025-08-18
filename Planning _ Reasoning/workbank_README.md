<!-- Original Repository Metadata
Repository: workbank
URL: https://github.com/SALT-NLP/workbank
Stars: 11
Language: Jupyter Notebook
Description: WORKBank Database derived from large-scale audit of worker desire and technological capability of AI agents for work.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 20:24:12
-->

# workBank (0⭐)

## 📘 Repository Link  
https:// github.com/S ALT-NLP /workbank

### 🏴‍☠️ Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- ** Evidence:** Foundkeywords: automationdesire, capabilityassessments, auditingframework  

## 🧾 Description  
WORKBank is a comprehensive database capturing worker preferences and AI agent technological capabilities for occupational task automation and augmentation. It includes survey data from 2,000+ U.S.-based professionals across 800 tasks and expert evaluations of AI feasibility. The dataset supports analysis of automation readiness, human agency levels, and skill shifts in the workforce. Visualizations include a central infographic highlighting the project's scope and goals.

## 🖋️ Paper Source  
- [Paper](https:/ /arxiv. org/ abs/2 50 6. 06 57 6) : Future of WorkwithAIAgents:AuditingAutomationandAugmentationPotentialacrosstheU.S.Workforce  
- ArXiv ID:  25 0  6 . 0   6  5  7   4  
- Authors: YijiaShao,HumishkaZope,YuchengJiang,JiaxinPei,DavidNguyen,ErikBrynjolfssond,DiyiYang  

## 🔍 Method/ Approach  
WORKB ank employs a multi-modal auditing framework combining:  
- Surveys with audio-enhance d interfaces to capture nuanced worker preferences  
- Expert ratings of AI technological capabilities  
- Mixed-effects modeling to analyze demographic and occupation-based patterns  
- Task metadata including descriptions, domains, and automation viability scores  

The dataset integrates both qualitative (audio transcripts) and quantitative (rating scales) data to provide a holistic view of automation potential and worker expectations.

## ✅ How toUse  
### Installation & Setup  
Install required libraries:  
```bash
pip install datasets pandas matplotlib seaborn
```

### Usage Examples  
Load worker desire data:  
 ```python
 from datasets importload_dataset

 worker_desire=load_dataset(" SALT -NLP /WORKBank ",data_files=" worker_data /domain_worker_desir es.csv ")[" train "]
 ```

Load expert ratings:  
 ```
 expert_ratings=load_ dataset (" SALT- NLP / WORKBank ", data_files= " expert_ratings / expert_rated_t echnological_capab ility.csv ") [" train " ]
 ```

Run analysis notebooks:  
```
jupyter notebook analysis/automation_ desire.ipyn b
```
Manual download option: [HuggingFace Dataset](https: // huggingface. co / datasets / SALT_NLP / WORKBank )

## 🎓 Citation  
```bibtex
@misc { shao2 02  05  futureworkaiag ents,
    title = { Future ofWorkwithAI Agents:AuditingAutomation andAugmentation Potentialacross theU.S.  Workforce },
    author = { Yij ia Shao  and  Humish ka Zope  and Yuc he ng Jiang  and J iaxin Pei  and David Nguye n  and Erik B rynjolfsson  and Di yi Yang },
    year = { 2 225 },
    eprint = {256.65 76 },
    archivePrefix = { arX iv },
    primaryClass = { cs.CY },
    url = { https: // arxiv. o rg / abs /255.6 656 }
}
```