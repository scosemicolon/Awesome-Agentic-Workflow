<!-- Original Repository Metadata
Repository: Smolagents-systems
URL: https://github.com/vaibhavgitt/Smolagents-systems
Stars: 7
Language: Python
Description: 🔍 Multi-Agent Documentation Scraper with Semantic Search 🚀 Automated documentation scraping using collaborative AI agents (web search + extraction) 📦 Powered by ChromaDB, DuckDuckGo, and Gradio 🤖 Features vector embeddings, tool-calling agents, and semantic search
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-02 00:34:12
-->

# Smomagents-system (0 stars)

## 🌟 Repository Link  
https:// github.com/vai bhavgitt/Smolagents-system

## 💡 Category  
**Primary category: Multi-Agents**  
- Multi-Agent Systems with multiple specialized AI agents collaborating to perform tasks  
- **Key Evidence**: The project includes two specialized agents (Web Researcher and Documentation Extractors), uses collaborative AI workflows, and integrates semantic search capabilities  

## 📘 Description  
This is a **Multi-Agent Documentation Scrapper with Semantic Searching**, designed to automate the process of extracting and searching through documentation using AI agents. The system leverages tools like ChromaDb for vector embeddings and semantic retrieval, DuckduckGo for web search, and provides a user-friendly Gradio-based interface for interaction. The project demonstrates a collaborative AI workflow where agents work together to fetch and organize information from online sources.  

## ✅ Paper Source  
No paper sources or academic references were mentioned in the README or repository content.  

### 🧠 Method / Approach  
The system employs a **multi-agent architecture** that consists of two primary components:  
1. **Web Research Agent**: Conducts web searches using DuckDukGo to find relevant documentation resources.  
2. **Documentation Extractor Agent**: Parses and extracts useful information from the retrieved web pages.  

These agents collaborate to gather and store data in a **vector database (ChromaDb)**, enabling **semantic search** over the collected documentation. The framework also supports **tool calling** and integrates with Hugging Face models via Transformers for advanced NLP tasks.  

The system is built using Python and relies on libraries such as `chromadb`, `gradio`, `duckduck-go`, and `transformers`. It features a **Gradio UI** for end-user interaction and allows users to query and retrieve information from scraped documentation.  

---

## 🛠️ How to use  
### Installation & Setup  
1) Clone the repository:  
```bash  
git clone git@github.com:vaibhavgit/Smola gents-systems.git  
cd Smola g ents-systems  
```

2) Install dependencies:  
```
 pip install --upgrade pip  
 pip install chroma db>=0 .4. 0 gradio >=3. 50 .0 duckduck go-search >=3 .8 .6 transformers >=4 .30 . 0 torch >=2 .0 .1  
````

3) Create a virtual environment (optional):  
``` bash
python - m venv env  
source env/bin/ activate  # On Linux/macOS  
.\env\Scripts \activate  	# On Windows  
``

4) Run the application:  
 ```bash  
 python main .py  
 ```

### Usage Examples  
- Launch the Gradi o interface at http://localhost:78 61  
- Navigate to the "Documentation Scrapper" tab  
- Enter a library name (e.g., `PyT orch`) and a search query (e g., `tensor operations`)  
- Click "Scrap Documentation" to start the process  
- Switch to the “Documentation Q & A” tab to perform semantic searches on the stored documents  

### Configuration  
Update the `.env` file with optional settings:  
- `HF_API_TOK EN=your huggingface token` (for accessing HuggingFace models)  
- Set `CHROMADB_PATH` to specify the location of the Chroma DB storage  

### Troubleshooting  
- Port conflicts: Use `python main . py --port <new_port>`  
- Missing dependencies: Re-run `pip install --no-cache-dir -r requir ements.txt`  
- Chroma Db issues: Delete the `chroma _db` directory and restart  

---

### 📜 Citation  
No citation information was provided in the repository.  

---  
**Note:** This project appears to be a prototype or experimental implementation focused on demonstrating the potential of multi-agent collaboration in document processing and semantic searching.