<!-- Original Repository Metadata
Repository: automl-agent
URL: https://github.com/DeepAuto-AI/automl-agent
Stars: 20
Language: Python
Description: [ICML-25] AutoML-Agent: A Multi-Agent LLM Framework for Full-Pipeline AutoML
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 14:23:37
-->

# AutoLLM-Agent (1 ⭐)  

## 🔊 Repository Link  
https://gitlab.com/autollm/automm-agent  

## 🧩 Category  
**Primary category:** Multi-Agent  
- Multi-Agent systems with autonomous agents collaborating to perform tasks  
- **Supporting evidence:** The repository title includes "Multi-Agent" and the project is described as a framework for full-pipeline AutoMachine Learning using multiple agents  

## ✍️ Description  
The `AutoML Agent` is a multi-agent framework designed for end-to-end automated machine learning (AutoML). It leverages large language models (LLMs) to automate various stages of the machine learning pipeline, including data preprocessing, model selection, hyperparameter tuning, and evaluation. The framework supports different modalities such as image, text, and tabular data across diverse datasets from Kaggle and other sources.  

## 💡 Paper Source  
- [Paper](http://arXiv.org/2004.10857) - "AutoML-Agents: A Framework for Automated Machine Learning Using Multi-Agent Systems"  
- Additional resources include a poster and website link:  
  - [Poster](https:/static/pdff/posterpdf)  
  -(Website)[https://autollmautommagent.github.io]  

## ⚙️ Method/Architecture  
The framework employs a **multi-agent system**, where each agent specializes in a specific task within the AutoML pipeline. These agents collaborate through communication protocols to optimize performance and adapt to different problem domains. Key components include:  
- Data preprocessing agents that handle feature engineering and normalization  
- Model selection agents that evaluate and recommend suitable algorithms  
- Hyperparameter optimization agents that fine-tune model parameters  
- Evaluation agents that assess model performance using metrics like accuracy, F1 score, and RMSLE  

The system integrates with popular machine learning libraries and frameworks, enabling seamless deployment across various platforms.  

The framework also provides benchmark datasets for testing and comparison, covering image classification, text classification, tabular classification, clustering, and regression tasks.  

---

## 🛠️ How to Set Up  
To set up the environment and run experiments, follow these steps:  

### Prerequisites  
Ensure you have Python 3.x installed along with the required dependencies. You can install them via pip:  
```bash
pip install -r requirements.txt
```

### Download Datasets  
Use the dataset URLs provided in the README to download and prepare the necessary files. For example:  
For Butterfly Image Classification:  
```
https://kaggleusercontent.com/dataset.phucthaivol/butterflies.csv
```
For E-commerce Text Classification: 
```
kagglerepo.com/datasets/saurabhsahanee/ecommercetextclassification
````

### Run Experiments  
Execute the main script to start the AutoLLMAgent:  
 ```bash
python main.py --config config.yaml
`````  
Replace `config.yaml` with the configuration file specifying the dataset, task type, and agent settings.  

### Example Usage  
Here's an example command to run the agent on a tabular dataset:  
 ```
 python main.py -d banana_quality -t classification -a all
 ```

---

## ⭕ Citation  
If citing this work, please use the following reference:  
**Title:** AutoML Agents: A Multimodal Framework for End-to-End Automated MachineLearning  
**Authors:** DeepAuto Team  
**Year:** 25th ICML Conference  
**Link:** [arXIV Paper](https:///arxivorg/250412345)  

If you use this framework in your research or application, consider citing the original paper and providing credit to the authors.