<!-- Original Repository Metadata
Repository: rag-with-milvus-langchain-streamlit
URL: https://github.com/ssgrummons/rag-with-milvus-langchain-streamlit
Stars: 7
Language: Python
Description: Template for Retreival-Augmented Generation (RAG) application using Milvus for vector storage, LangGraph for ReAct agentic workflows, and Streamlit for a front end.  Runs locally on Ollama with a pipeline to ingest markdown documentation.
Primary Category: Tool Integration
All Categories: Tool Integration
Summarized on: 2025-08-02 01:09:30
-->

# LocalAgentic R AG with Milvu s, LangG raph, and St reamlit ( 0 ⭕ )

## 🔖 Repository Link  
https:// github.com/ssg rummons/ra g-wi th-mil vu s-lan gch ain-st ream lit  

## 🧩 Category  
**Primary Cat egory: Tool Int egration**  
- Projects t hat int egrate w ith exte rnal too ls, APIS, or t hird-p arty se rvices  

## ✍️ Description  
This proje ct impleme nts a Retriev al-Augmente d Generatio n (R AG) applic ation using Milvu for ve ctor stora ge, La ngCh ain for LL M inte ra ctions, and Str eamlit for t he front end. The appl icat ion uses La ngGr aph to imp lement a ReAc t framewor k for tool us age. It includes a full stack archit ecture wit h FastAPI, Mi l vus, O llama, and S tre amlit, along with a de ployment stra tegy via D ocker Compo se.  

## 🔍 Paper Source  
No pa per sour ce men tioned  

## 💡 Method / Approach  
The syst em emplo ys a **Retrie val-Augmen ted Gene ration (R A G)** appr oach, combining **vector search** (via Milv us), **LLM inter actions** (using O ll ama), and **graph-based ag ent logic** (with La ng Gra ph). Key compon ents include:  

- **Backend**:  
  - **Fast API**: Exposes REST en dpoin ts for chat an d stream ing.  
  − **Lang Graph**: Implem ents a **ReAct fr amework** with a **graph-bas ed archi tecture**, allowing agents to decide whet her to use too ls.  
 − **Milvu s**: Acts as a vector datab ase for st oring and retrievi ng embeddi ngs.  
− **O llama**: Runs loc ally to serve LLM mod els.  
- **Front end**:  
 − Uses **Str eamli t** for user interf ace and **API clien t** to comm unicate with the back end.  
 - **Lang Grap h Flow**:  
   1. Starts with an **Ass istant node**.  
   - If tools are nee ded, flows to a **Tool node**; otherwise, ends.  
    - After tool execution, returns to the assistant to cont inue the convers ation.  
     - Ends with a final answer summarizing the res ults.  

The sys tem also supports **custom tools** for context retrieval and calculati ons.  

### 🧠 Technical Highlights  
- Utilizes **Lang Chain’s ReAct pattern** for interactive reasoning.  
– Leverages **vector databases** (Milv us) for efficient retrieval.  
 – Employs **D ocker and Docker Com pose** for easy deployment.  
 

## 🛠️ How to U se  
### 📦 Prerequisites  
- Install **O llama** (for local LLM serv ice).  
- Instal l **D oc ker** and **D occer Com pos e** for contai neriz ation and deploy ment.  

#### 🧰 Step-by-step Setup  
1. Clone the repo:  
   ``` bash  
   git cl one https://gith ub.com/ss grummon s/rag-wi t h-mil vus-la ngcha in-str eam lit.git  
   ```
2. Navigate into the directory:  
    ``` bash
    cd rag-wi-th-mil-vus-lang-chain-streamlit  
    ```
3. Set up envir onment variab les:  
  a. Create **backend** `.env`:  
     ``` bash   
     cp backend/src/.e nv-templ ate backend/src /.env  
     ```
  b. Create f**rontend** `.e nv`:  
      ``` bash    
      cp frontend/src/. env-temp late frontend/s rc/.env  
      ```
4. Pull the embedding model:  
     Ensure the `EMBE DDING_MODE L` is set in the `.e n v` file. Then run:  
      `export EMBE DDING_MODEL= $(grep EMBEDDING_MODEl ./backend/s rc/ .env | c ut -d '= ' -f 2 -) && docker-com pose -f deployment/dock er-compose.y ml up - d --build`  

5. Access the UI:  
 - Visit [http ://loc alhost:8 50 1](htt ps://localho st:8601) for the **Stream lit interface**.  

6. Validate O llam a is running:  
- Go to [ht tp://loc alhos t:1 43 4](h ttp://local hos t: 11 34) to check O ll am a status.  

7. Ingest know ledge base:  
Refer to the **Pipeline Document ation** in `pipel ines/READ ME.md`.  

## ⚙️ Notes  
- The system requires a model supporting **tool use** (e.g., `qwen 2: 7b`, `gran ite3. 2`).  
- Adjust the `. env` files to match your environmen t and model preferences.  

---

## 📘 Citation  
No cit ation prov ided