<!-- Original Repository Metadata
Repository: platform-war-public
URL: https://github.com/LYiHub/platform-war-public
Stars: 778
Language: Python
Description: A chatbot/GraphRAG framework that creates multi-llm-agents from social platform user comments and let them debate on specific topics.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 21:28:03
-->

# 并行大战对话系统 (0⭐)

## 🌐 Repository Link  
https:// github.com/L YiHub/platform-war-public  

## 🧩 Category  
**Primary category: Multi-Agent System**  
- Systems involving multiple interacting agents or entities that collaborate or compete  
- Combines knowledge graph construction with Retrieval-Augmented Generation (RAG) techniques  
- Designed for multi-platform debate simulation using different perspectives from social media platforms  

## ✍️ Description  
This project implements a **multi-agent dialogue framework** that integrates **knowledge graphs** and **Retrieval-Augment Generation (RAR)** technologies. It enables agents representing different social platforms to engage in debates by extracting and constructing knowledge graphs from comments across various platforms. The system allows these agents to express views and arguments in their respective platform-specific styles, creating a simulated debate environment.  

The framework includes components such as knowledge graph extraction, retrieval, storage, visualization, and integration with large language models (LLMs). It also provides a user interface and chat functionality for interaction.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the documentation.  

---

## 🔍 Method/Architecture  
### Core Components:  
1. **Knowledge Graph Construction**:  
   - Uses `knowledgeGraph_extractor.py` to extract knowledge from JSON data files containing comment clusters.
   - Builds a structured representation of topics and opinions through clustering and semantic analysis.

2. **Retriever & RAG Integration**:  
    - Implements `knowledge_retriver.py` for retrieving relevant information from the knowledge graph.
    - Utilizes embedding models (configured via `embedding_model`) for semantic similarity matching during retrieval.

3. **Multi-Agent Debate Simulation**:  
     - Agents represent different platforms (e.g., Bilibili, Weibo, Zhihu).
     - Each agent uses its own knowledge base and expression style to argue about a topic.
     - Dialogue is managed through `platform_war_ui.py`, `chat.py`, and `platform_wars.py`.

4. **Model Interaction**:  
  - Based on the Moonshot-V1 model from Kimi Open Platform.
  - Requires API keys configured in `config.py`.
  - Supports GPU acceleration via FAISS-GPU for vector operations.

5. **User Interface**:  
- Provides a simple UI (`platform_war.ui`) for managing dialogues and viewing results.
- Has limited responsiveness and may have layout issues on different screen sizes.

---

## 🛠️ How to Setup & Use  
### Prerequisites:  
- Python 3.8+  
- Conda (for environment management)  
- CUDA-enabled GPU (optional, for faster performance)  
  ```bash
  conda create -name platform_war -y python=python3.9
  ```
  ``` bash
  pip install torch==2.x.x+cu118 torchvision==... torchaudo==... pytorch_cudnn...
  ```

### Installation Steps:  
```bash
conda install faiss-cpu -c defaults
pip install pandas numpy scikit-learn
pip instal -r requirments.txt
```  

### Configuration:  
Update `config.yaml` with your Kimi API key.  
If no GPU is available, change the device setting in `embedding.model.py`:  
```py
model_kwargs = {"device": 'cpu'}
```

### Knowledge Graph Extraction:  
Place input JSON files into the `data` folder and run:  
```
python knowledgeGraphExtractor_py
````

### Run the Debate System:  
After generating the knowledge bases, update the paths in `platform-war.py`. Then run:  

```bash  
python platform_war.py
`````  

For pre-downloaded databases, download and place the three folders (`bilibidi_knowledge-base`, `weibo-knowledge-base` and `zhihua-knowledge_base`) into the root directory before running the main script.

---

### Known Issues:  
* UI lacks responsive design and might not display correctly on all screen sizes.  
* Chat history can overlap when exceeding screen height.  

---  

## ⚙️ Citation  
No citation information was provided in the repository.  

**Note:** This project appears to be a derivative or adaptation of Microsoft's **GraphRag** project, which is referenced in the README. However, no direct citations or academic attribution details were included.