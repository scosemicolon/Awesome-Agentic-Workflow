<!-- Original Repository Metadata
Repository: openai-swam-simple-rag
URL: https://github.com/lesteroliver911/openai-swam-simple-rag
Stars: 10
Language: Python
Description: This repository demonstrates a simple OpenAI Swarm-based system for multi-agent orchestration with Retrieval-Augmented Generation (RAG). It handles tasks like summarization, sentiment analysis, keyword extraction, and document search using FAISS and OpenAI models, showcasing the power of collaborative agents.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated
Summarized on: 2025-08-01 21:19:03
-->

# open ai-swam_simple_rag (1 ⭐) 

## 🔖 Repository Link  
https:// github.com/ lesterolier912/openai_swam_simple rag  

## 🧩 Category  
**Primary category:** Multi-Agent  
- Multi-Agent Systems with multiple specialized AI agents working collaboratively  
- ** Evidence:** Found keywords "multi-agent", "Swarm framework", "specialized agents"  
- Additional relevant categories: Orchestrator, Retrieval-Augmentation, NLP  

## ✍️ Description  
This repository implements a simple demonstration of Open AI Swarm for orchestrated multi-agent systems combined with Retrieval Augmented Generation (**RAG**) techniques. The project enables collaborative task execution through specialized agents performing text analysis, document search, and generation tasks using OpenAI models and FAISS vector search. The solution supports functionalities like sentiment analysis and document summarization.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the documentation.  

### 🧠 Method/ Approach  
The system leverages the **OpenAI Swarm framework**, which allows for the creation of multi-agent environments where different agents specialize in specific tasks. Key components include:  
- A **Swarming Architecture** enabling coordination among multiple agents.  
- Integration with **FAISS** for fast similarity-based retrieval of documents.  
Each agent utilizes **Open AI's G PT-3 .5-t urbo** model to process inputs and generate outputs.  
The RAG pipeline enhances query responses by retrieving relevant contextual information from a corpus before generating final answers.  

The system is designed for **command-line interaction**, allowing users to load text files and request tasks such as summarization or sentiment analysis.  

---

## 🛠️ How to use  
### Installation  
1. **Clone the repository**:  
   ```bash  
   git clone git@github.com: le stero l i ver91 2/ openai_sw am_s imple_r ag.git  
   cd open ai_swam_s imp le_r ag  
   ```
2. **Install dependencies**:  
    ``` bash  
    pip instal l - r requi rements.txt  
    ```
3. Setup **environment variables**:  
     Create a`. env` file with your Open AI API key:  
     ```bash   
     OPENAI_ API_KEY= your_open_ai_api_key  
     ```

### Usage  
1 Run the application:  
   `python app.py`  
2 Interact via CLI:  
    - `load_document s`: Load a text document for analysis  
    E.g., `User: lo ad_d ocuments`  
    Enter file path when prompted  
    Example: `/path/to/y our/d ocument.txt`  
3 Query the agents:  
      - `summarize th is docu ment`  
      E.g.: `User : Su mmarize t his do cument`  
4 Exit:  
       `ex it`  

---

### 📌 Example Commands  
```bash  
User: l oad_docum ents  
Enter the pa th to the te xt fil e: /pa th/t o/yo ur/do cu ment.txt  
Document loaded succe ssfully. Cont ent len gth:  1 43 52 0 ch aracters  
User : Sum mariz e this d ocument  
Text Ana lyzer: [Genera ted sum mary]  
```

## 📘 Citation  
No citation information was provided in the repository.  

---  
*Note: This summary has been generated based on the provided README content and repository metadata.*