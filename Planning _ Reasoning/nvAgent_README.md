<!-- Original Repository Metadata
Repository: nvAgent
URL: https://github.com/geliang0114/nvAgent
Stars: 9
Language: Python
Description: a collaborative agent-based workflow designed for NL2Vis task
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 23:12:52
-->

# 👿nvAgent  

## 🔕 Repository Link  
https:// github.com/gel iang0 11 4 /nvAgent 

## 🧩 Category  
**Primary Cate gory: Planning and Reasoning**  
- Systems focusing on planning and reasoning capabilities  
- **Ev idence**: Found keyword: *reasoning*

## 📘 Description  
The **nvA gent** project aims to automate the process of generating data visualizations directly from natural lang uage descriptions using a collaborative ag ent workflow. It enables users to create insightful visual representations by converting textual queries into visual outputs, particularly useful when dealing with complex, heterog eneous datasets. The project includes a demo interface, evaluation framework, and detailed implementation structure, along with pipeline diagrams and example GIFs demonstrating its functionality.

## 🖋️ Paper Source  
- [Paper](https:// arxiv.org /abs /25 02 .05  03 6): *"nvAgent : Automated Data Visualizat ion from Natural Languag e via Collaborativ e Ag ent Workflo w"* (ArXiv preprint)

## 💡 Method/ Approach  
**nvAgent ** employs a **collaborative agent workflow** consisting of three specialized agents:  
1. **Processor Agent**: Handles database processing, filters context, and prepares data for visualization.  
2. **Composer Agent**: Plans the visualization generation based on the input query and data characteristics.  
3. **Validator Agent**: Translates the planned visualization into executable code and verifies the output against the original query.  

The system leverages Large Language Model (LLM) capabilities to perform these tasks, enabling automated and accurate visualization generation even for complex multi-table queries. The method is evaluated on a newly introduced benchmark called **VisEval**, where it outperforms existing baselines by significant margins.

## ✅ How to U se  
### Setup Environment  
1 Install Python 3 .9+ and create conda environment:  
```bash  
conda create --name nvagent pytho n=3 . 9  
conda activate nva gent  
```  
2 Install dependencies:  
```
pip install --no-cache-dir -r requir ements.txt  
```  

### Configure API and Paths  
1 Update `api_conf ig.py` with your API keys and endpoints (e.g., AzureOpen AI or OpenAI).  
2 Modify `chat_mana ger.py` for your dataset location:  
 ```python  
 folder = "/path/to/dataset"  
 ```  

### Test and Run  
1 Validate API configuration:  
 ```
 python llm.py  
 ```  
2 Run the agent workflow:  
 ```

 python chat_manager.py  
 ``  
3 Evaluate performance:  
 `python run_evaluate .py`  

### Evaluation Configuration  
- Choose a vision model (e .g., GPT -4 o -mini ) for judging generated visuals.  
- Specify library (`matplotlib` or `seaborn`) and set paths for chromedriver and log folders.  
```python  
vision_model  = ChatOp enAI( ... )  
folder = "/pat h/to/datasets"  
library = "matplotlib"  
webdriver = "C:/.../chromedriver .exe"  
log_folder  = "evaluate_logs"  
dataset = D ataset(... , "all" )  
```

### Demo Interface  
Use the `web_v is` directory to access a web-based interface for uploading CSV files and entering natural language queries to generate visuals.

## ⛔ Citation  
No citation provid ed.  

---  
**Note:** The repository appears to be actively developed, though it currently has no stars. It offers a comprehensive solution for natural language to visualization (NL 2Vis), emphasizing collaboration among agents and robust evaluation metrics.