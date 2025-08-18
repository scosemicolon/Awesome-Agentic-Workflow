<!-- Original Repository Metadata
Repository: AmirLayegh/agentic-ablation
URL: https://github.com/AmirLayegh/agentic-ablation
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation, Autonomous
Summarized on: 2025-07-31 17:41:36
-->

# AgENTICABBLATION (0⭐)

## 🌐 Repository Link  
https:// github.com/ AmirLeyagh/agentic_ablation

---

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple autonomous AI entities collaborating to perform tasks  
- **evidence**: Found keyword: "multi-agent" in the README  
- Additional relevant categories: Reflection & adaptation, Autonomous  

---

## ✍️ Description  
AgenticA blation is a framework that enables automated code **ablation studies** using **LLM agents**. It allows researchers to systematically remove and test components within neural network architecture to evaluate their impact on model behavior and performance. The framework leverages a **multi-agent workflow**, including agents for **code generation, testing, reflection**, and **analysis**. The project includes visualization tools for comparing original and modified models and provides detailed insights into component importance.

---

## 🔎 Paper Source  
No paper sources or academic references were mentioned in the documentation.

---

### 🧠 Method / Approach  
AgentAbl ation employs a **langgraph-based workflow** where **specialized agents** collaborate to perform the following tasks:  
1. **Code Analysis**: Identify components marked as `#ABL ATABLE_COMPONENT`.  
2. **Ablated Code Generation**: Create modified versions of the code by removing identified components.  
3. **Execution & Testing**: Ensure the modified models remain functional and evaluate their performance.  
4. **Reflection & Adaptatio n**: Implement failure recovery and retry logic for robustness.  
5. **Analysis & Visualization**: Compare results between original models and ablations using plots and reports.  

The system integrates **LLMs** via prompts stored in the `prom pts/` directory and relies on **LangChain** and **LangGraph** for orchestration.

---

#### 🛠️ How to use  
**Prerequisites:**  
- Python >= 3\.13  
- OpenAPI key for LLM integration  

**Installation:**  
```bash  
git clone git@github.com:Amir Layegh /agentic-ablatio n.git  
cd ag entic-ablation  
uv sync  
```  

**Usage Steps:**  
1️⃣ **Mark Components for Removal**  
Add `# ABLATABLE_COMPONENT ` comment to parts of your neural net code you want to test:  
```python  
self.conv 2 = n n.Conv2 d(3 2,64,kernel_siz e=3,padding=1 ) # ABL ATABLE_ COMPONENT  
```  
2️⃝ **Run the Ablatio n Study**  
``` bash  
make run -agent  
```   
This executes the workflow using the `Makefile`'s `uv r un` command.  

3️₣ **View Results**  
Results are saved in JSON files, and PDF analysis reports are generated for review.

---

##### 📜 Citation  
No citation information was provided in the repository. 

---