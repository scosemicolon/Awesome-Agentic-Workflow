<!-- Original Repository Metadata
Repository: llamp
URL: https://github.com/chiang-yuan/llamp
Stars: 84
Language: Jupyter Notebook
Description: A web app and Python API for multi-modal RAG framework to ground LLMs on high-fidelity materials informatics. An agentic materials scientist powered by @materialsproject, @langchain-ai, and @openai
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 04:09:45
-->

# llamm (0⭐)

## 📘 Repository Link  
https:// github.com/ chiang- yuan/ llamp

---

## 🧩 Category  
**PrimaryCategory:** Single Agent  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

---

## ✍️ Description  
LLaMp is a **multimodal retrieval-Augmented Generation (RAGE)** framework based on **hierarchical ReActagents**, enabling dynamic and recursive interaction with the **Materials Project** database. The system grounds large language models (LLMs) on high fidelity materials informaticsknowledge to reduce hallucinations during material science-related queries. It leverages **LangChain** for modularity and extensibility, supporting both **API-based interactions** and **Docker-based web interfaces**. The project aims to make advanced materials knowledge accessible via conversational interfaces.

---

## 💡 Paper Source  
- [LLaM: LargeLanguageModelMadePowerfulforHigh-fidelityMaterialsKnowledgeRetrievalandDistillation](https:/ /arxiv. org/ abs/ 24 01  17 2 44 )

---

## 🔧 Method/ Approach  
LLAMP employs a **retrieval-augmentated generation (ReAct)** framework where LLM interacts with external databases like the **[Materials Project]**(https:// materialsproject.org), using **hierarchal agents** to perform multi-step reasoning and query resolution. Key components include:

- **Multimodal Input Handling**: Supports text and potentially other modalities.
- **Hierarchical Agents**: Enables complex decision-making by breaking tasks into subtasks.
- Integration with **Langchain** for modular design and extensitivity.
- Dynamic and recursive querying of materials databases to ensure factual grounding.
- Optional **atomistic simulation support** via libraries such as ASE, MACE-TORCH, etc.

The system is designed for **research reproducibility** and allows extension to new APIs or datastores.

---

### 🛠️ How toUse  
#### Installation & Setup  
1. Clone the repository:
   ```bash
   git clone https: //github.com/chiang-yuan /llamp. git
   cd llamp /api
   pip install - e .
   ```

2. For optional atomistic simulation:
   ```
   pipinstall ase atomate 2 jobflow mace -torch
   ````

3. To run the Docker web interface:
   ```
   docker-composeup--build
   ``` 

#### Usage Examples  
- Run the Colab notebook for interactive chat:
  [Colab Notebook Chat](http: //colab. research. google. com /github /chiang -yuan / llamp/blob /main /experiments /00 -notebook -chat. ipynb)

- Develop locally by setting up environment:
  ```
  cp . env. example . env.local
  docker-compose-up
  ```

---

## ⚙️ Citation  
If youuseLLa Mp inyourresearch,pleaseciteourpaper:

```latex
@ article {chiang 2o24 lla mp,
  author = {Chiang,Yuan and Chia -Hong Chou and Janosh Rie besell},
  title = {LLa MP: Large Lang uage Model Made Powerfu l for High -fidelity Materi als Know ledge Retri eval and Distill ation},
  journ al = {arX iv prepr int arX iv:2 21. 1 72 14 },
  year = {20 2 }
}
```