<!-- Original Repository Metadata
Repository: AgenticEvals
URL: https://github.com/alevret/AgenticEvals
Stars: 15
Language: Jupyter Notebook
Description: Simple Agentic AI system that leverages Semantic Kernel to orchestrate end-to-end workflow between user (human) and an agent equipped with tools. Evaluate the system through built-in evaluation methods with the Azure AI Foundry SDK and the Azure AI Evaluation library. 
Primary Category: Autonomous
All Categories: Autonomous, Hybrid
Summarized on: 2025-08-01 17:29:30
-->

# AgENTIC-EVALS (0⭐)

## 🌐 Repository Link  
https:// github.com/ alevret / Agentic Evals

---

## 🧩 Category  
**Primary category: Autonomous**  
- Systems that operate independently without human intervention  
- **Key evidence**: The system autonomoulsy generates evaluation datasets and runs assessments  

**Additional relevant category: Hybrid**  
-- Combines different components or technologies (e.g., AI models, databases) to achieve functionality  

---

## ✍️ Description  
AgenticEval is a framework for building and evaluating agentic artificial intelligence systems. It enables the automatic generation of evaluation datasets, followed by assessment using three core metrics: **tool call accuracy**, **intent resolution**, and **task adherence**. The framework integrates with Azure Cosmos DB and Azure AI services to provide comprehensive evaluation capabilities. A visual representation of the evaluation results is displayed via the AzureAI Foundry platform.  

---

 ## 📜 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.  

--- 

## 🔍 Method/ Approach  
The system employs an **agentic AI** approach, where an AI agent operates autonomously to perform specific tasks. Key aspects include:  

- **Dataset Generation**: Automatically creates a tailored dataset for evaluation purposes.  
- Integration with **Azure Cosmos DB** for storing and retrieving data.  
  - Requires enabling **Full-text & Hybrid search** and vector search features.  
 - Utilizes **Azure AI Evaluation Library** to compute performance metrics like task adherence, tool accuracy, and intent resolution.  
  
The modular design allows for easy extension of evaluation methodologies or integration into larger applications.  

The workflow includes:  
1. Deploying and configuring Cosmos DB.  
2. Generating evaluation data.   
3. Running evaluations using Jupyter notebook scripts.  
4. Exporting results to Azure AI Foundations for visualization.  

Visual output is presented via the **AzureAI Foundrys' Evaluation UI**.  

---
## 🛠️ How to use  
### Prerequisites  
- Azure Cosmos Database with Full-text & Vector Search enabled  
- Python 3.x installed  
- Git client  

### Steps to Setup and Run  
1️⃣ Clone the repository:  
```bash
git clone https:/ /github.com /alev ret /Agentic E vals.git
cd AgenticEval s
```

2️⃝ Install dependencies:  
```
python -m virtualenv . ven v
. \.venv \Scripts \activate
pip install - r requirements.txt  
```

3️₰ Set up environment variables:  
- Rename `.env.sample` to `.env` and fill in required values.  

4️⁴ Test the application:  
 ```bash
py main.py  
````

5️ⵀ Generate evaluation dataset:  
 ```
py generate_evaluation_ data.py  
 ```

 6️ⶀ Evaluate the agentic system:  
  ```
py .\ evals \evaluate_ag entic_app.ip yn b
 ```

---

## ⚙️ Citation  
No citation information was provided in the repository.  

----  
*Note: This summary has been crafted based on the given README content and metadata. The categorization reflects the observed functionalities and technical characteristics.*