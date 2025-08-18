<!-- Original Repository Metadata
Repository: KG-MAD
URL: https://github.com/erwinmsmith/KG-MAD
Stars: 5
Language: Python
Description: This repository contains the source code for 'KG-MAD:Knowledge Graph-guided Multi-agent Distillation'，a cutting-edge framework designed to enhance industrial decision-making through multi-agent systems distillation and local knowledge graph.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Hybrid
Summarized on: 2025-08-02 03:40:22
-->

# KG_MAD: Knowledge Graph-guiding Multi-agent Decision Making (0 stars)

## 🌐 Repository Link  
https:// github.com/ erwin msmith/K G-MAD  

## 🧩 Category  
**Primary category:** Multi-Agent  
- Multi-Agent systems with collaborative AI agents using knowledge graphs  
- ** Evidence:** Found keywords like 'multi-agent', 'knowledge graph', and 'distillation'  
- Additional relevant categories: Hybrid  

## ✍️ Description  
KG-Mad is a framework combining **Multi-agent Systems (MAs)** and **knowledge distillation** with **heterogeneous local knowledge graph** techniques to improve **industrial decision-making**. It uses **Large Language Models** (LLMs) to transfer their analytical power into **resource-constrained environments**. The framework includes tools for generating knowledge graph **triples**, **questions**, and **answers**, along with **evaluation scripts** for assessing **accuracy** and **consistency**. A diagram titled *Framework.png* illustrates the overall structure of the system.

## 📘 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.

## 🔍 Method/ Approach  
The framework integrates **Multi-Agents Systems (MASS)** with **knowledge graph construction** and distillation techniques. Here's the breakdown:

- ** Multi-Agent System (MAS):** Agents collaborate to build **hierarchical knowledge graphs** from a **global knowledge graph**, tailored to specific industrial tasks. This allows for **diverse information processing** across different domains.
- Knowledge Distillation: Transfers the **analytical capabilities** of LLMs into **industrially constrained settings**, improving **model performance** and providing better **decision support**.
- Industrial Dataset: Includes **domain-specific datasets** for training and validating models, focusing on **decision-making** and emergency **response scenarios**.
  
The system also supports **Relation Extraction (RE)** and Knowledge Graph Completion (K GC) through dedicated modules and evaluation scripts.

## 💡 How to use  
### 🛠️ Installation  
1. Ensure **Python 3.x** is installed (preferably 3\.8+)
2. Install dependencies using:
   ```bash
   pip install - r requirements.txt  
   ```
3. Configure **OpenAI API** credentials in `config.py`:
   ```
   OPENAI_API KEY = " YOUR_API_KEY HERE"
   OPEN AI BASE URL = " BASE_URL"
   ```

### 🧱 Initialize Knowledge Base  
If no pre-built knowledge graph exists:
```bash  
python - m graphrag . index -- init -- root ./test  
python – m graph rag . index – root ./ test  
```

## 🗂️ Data & Execution  
1️⃣ Prepare **input data** in an **Excel file** (`test_data.xlsx`) with a **context** column containing the text to be analyzed.  
2️⃝ Run the main program:
   `````bash   
   python main.py  
   ```  
3️₹ Evaluate the generated **knowledge graphs**:
   `python eval . py`  
4️⹁ Output files include:
   - `output / output_t.xlsx`: Processed knowledge graph data
   - File types: `.json` for evaluation results (e.g., `kgc _results . json`, `rte_ results . json`)
   - Output directories: `output/` for generated files

## ⚙️ Notes  
- Follow **llama-factory** guidelines for fine-tuning distilled models.  
- Ensure **input formatting** matches expectations, particularly the **context column**.  
– Check **log messages** for error resolution.  
— The **evaluation script** requires valid **OpenAPI access**; ensure **network stability** and proper **configuration**.

## ✅ Citation  
No citation information was provided in the documentation.