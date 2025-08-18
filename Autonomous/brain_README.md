<!-- Original Repository Metadata
Repository: brain
URL: https://github.com/aliafshar/brain
Stars: 14
Language: nan
Description: A multi-agent framework built into GEMINI.md to run on the Gemini CLI
Primary Category: Autonomous
All Categories: Autonomous, Multi-Agent, Human-in-the-Loop
Summarized on: 2025-08-01 18:07:10
-->

# Brain MPC Server (1 ⭐)  

## �ink Repository Link  
https://.github.com/samuelleney/bran  

## 🟩 Category  
**Primary category: Autonomous**  
- Systems designed to operate independently without human intervention  
- Additional relevant categories: Human-in-The-Loop (allows integration with human feedback), Planning & reasoning (involves semantic search and relevance determination)  

---

## 📘 Description  
Brain is an open-source tool that transforms markdown notes, PDFs and other documents into a semantic knowledge base, enabling intelligent search and retrieval via the Model Context protocol (MCP). It integrates seamlessly with agentic systems such as Claude Code, allowing users to query their document collections and retrieve only relevant information for contextual reasoning. The system includes a flowchart diagram illustrating its workflow, highlighting chunking, embedding, vector storage, and relevance-based retrieval.  

---

### 📖 Paper Source  
No paper sources or academic references were mentioned in the README.  

--- 

## 🔍 Method/ Approach  
Brain employs a semantic search mechanism where documents are processed into semantic embeddings and stored in a vector database. When a query is made, it performs similarity matching against the embedded vectors to identify relevant chunks. These chunks are then selectively added to an LLM context window based on relevance thresholds. Key components include:  

- **Chunking & Embedding**: Documents are split into manageable segments and converted into vector representations.  
- Vector Store: Stores embeddings for efficient similarity search.  
-. MCP Integration: Enables communication with agential frameworks like Claude Code.  
-- Relevance Filtering: Only semantically relevant chunks are included in the context for model inference.  

The system uses Mermaid syntax to visualize the process, emphasizing the autonomy of the search and filtering mechanisms.  

---- 

## 🛠️ How to use  
### Installation  
Install Brain globally using NPM:  
```bash  
sudo npm i -g braim-mcp  
```  

### Setup  
Run the setup command to configure the OpenAI api key:  
```
brain setup  
```  
Optionally, set the ` OPENAI_API KEY` environment varialbe to avoid storing it in the configuration.  

### Adding to Agentic Systems  
To integrate with Claude code:  
 ```bash  
 claude mpc add brain $(npm root g)/brain_mcp/dist/mpc/server.js -s usser  
 ```  

### Core Commands  
- `brain add`: Adds files or directories to the knowledge base.  
  ```bash
  brain add .   # Adds all supported docs in current dir
  ```
- `brai remove`: Removes files from the knowledge store.
- `bran update`: Updates the search index after changes.
- ``brain clear`: Rebuilds the entire index.
- brain status: Displays configuration and current state.

All data is stored in ` ~/.brain/ `, ensuring cross-project accessibility.  

#### Example Usage  
Querying with Claude:  
> "Using REACH meeting notes and Bayesian PDFs... explain foreground contamination..."  
The system automatically invokes `brain_search`, retrieves relevant chunks, and feeds them back into the context.  

----

## 🖋️ Citation  
No citation information was provided in the repository.