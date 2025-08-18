<!-- Original Repository Metadata
Repository: Alibaba-NLP/MaskSearch
URL: https://github.com/Alibaba-NLP/MaskSearch
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning
Summarized on: 2025-07-31 17:21:45
-->

# MaskScan: A Unified Pre-Train Framework for Enhancing Agentic Searching Capabilities (0 stars)

## ⛔ Repository Link  
https:// github.com/ Alibaba-N LP /MaskSearch  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-Agent systems with collaborative AI entities  
- **Other relevant categories:** Planning &Reasoning  

## ✍️ Description  
MaskSearch is a novel universal pre-training frame-work designed to enhance the agentic search capabilities of large language models (LLMs). The framework introduces the Retrieval-Augmented Mask Predictions (Ramp) task, which enables models to learn from search tools and acquire universal retrieval skills. It combines agent-based methods with distillation techniques to generate high-quality training data. The project includes detailed implementation guides and experimental results showing improved performance across various downstream tasks. Visual aids like figures and tables are included to illustrate the framework's structure and performance metrics.

## ✅ Paper Source  
- [arXIV link](https:/ /arxiv. org/ abs/2 50 5. 2 02 85 )  
- Title: *MaskSearch*: A UniversalPre-TrainingFramework toEnhanceAgenticSearchCapability  
- Authors: WeiqiWu, XinGuan, ShenHuang, YongJiang, PengjunXie, FeiHuang,JiuxinCao,HaiZhao,JingrenZhou  
- Year:  25  
- EPrint:  arXIV:25 05 .2  0 28 5  
 

## 🔧 Method/ Approach  
MaskScan employs a multi-step training pipeline to improve the search abilities of LMs. Key components include:  
- The **RAMP Task**: Models are trained to predict masked spans using search tools, thereby learning retrieval and logical reasoning skills.  
- A **multi-agent system** comprising a planner (to set goals), rewriter (to refine queries), and observer (to monitor progress).  
- An evolving **teacher model** generated via distillation to guide student models during training.  
The framework also supports two types of training: Supervised Fine-Tuning (SFT) and Reinforcement Learning (RL), with guidance from existing projects such as LLaMA- Factory, Search-R1, and ZeroSearch.

## 💻 How toUse  
### Installation  
Install dependencies using pip:  
```bash  
pip install  -r  requirements.txt  
```  

### Setup  
Replace API keys in these files:  
`src/RAM P/model.py `, `src/ multi_agent/model. py `, and ` src/multi_ agent/web_news_ get.py `.  
Update placeholders with your DASHSCO PE API KEY and GOOGLE API KEY.  

### Usage Steps  
#### Step  1: Generate RAPM QA Data Using Wikipedia  
```python  
python gen_ qa.py \  
   --model  "$model " \  
    -- corpus  "Wikip edia Directory " \   
    -- output_path  "output_ path "  
```  
####  Step 4: Construct CoTTrajectories  
``` python  
python cot_ construct.py \   
   -- model  "$ model " \    
   -- dataset  "dataset " \     
   -- output_ path  " output_ pa th "  
```
#### Step3: Train with S FT/RL  
For SFT: Refer to [LLama-Factory] (https://git hub.com/ hiyouga /LLa MA-Fac tory ).  
For RL: Referencing [Search- R1 ](https ://github.com /PeterGriffin Jin/Search-R 1)  and [Ze roSearch]( https:// github. com/ Alibaba -NLP /ZeroSearch )

## 📘 Citation  
```bibtex  
@ article {wu2 26 masksearchunivers alpretrainingframe work,  
      title ={MaskSearch :AUniversalPre- TrainingFrameworkToEnhance Ag enticSearchCapability },  
      author ={Weiq i Wu and X in Guan an d Shen Huang an d Yong J iang an d Peng jun X ie an d Fei H uang an  d Jiux in C ao an d Hai Z hao an d Jing ren Z hou },  
     year ={20  5 },  
       eprint ={25   5 . 2   8  8 },  
        archivePrefix ={arX iv },  
         primaryClass ={cs.C L },  
          url ={https : //arxiv .org /abs /25    5  .  9 }  
}  
```