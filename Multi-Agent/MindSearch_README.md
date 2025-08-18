<!-- Original Repository Metadata
Repository: MindSearch
URL: https://github.com/InternLM/MindSearch
Stars: 6502
Language: JavaScript
Description: 🔍 An LLM-based Multi-agent Framework of Web Search Engine (like Perplexity.ai Pro and SearchGPT)
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-07-31 19:05:27
-->

# Open `.env `and add yourkeys and model configuration s (0⭐)

## 📘 Repository Link  
https:// github.com/ InternLM / MindSearch  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## 💡 Description  
MindSearchis aproject focused on developing a deep AI searcher that mimics human cognitive processes. It enables concurrent multi-query searching and supports various search engines like DuckDukGo, Bing, Brave, Google, and Tencent. The system includes both backend APIs and frontend interfaces (React, Gradio, Streamlit), allowing flexible deployment and interaction. The project emphasizes asynchronous agent operations and modular design for easy customization of search engines and models.  

## ✍️ Paper Source  
- [Paper](https:/ / arxiv.org / abs / 24 07 . 2 01 83 ) : [MindSearch:MimickingHumanMindsElicitsDeepAISearcher](https: // arxiv . org / abs // 2307 218 3 )

## 🔧 Method / Approach  
Mind Search employs a **single-agent architecture**, where the agent interacts with external search engines to retrieve information. Key components include:  
- **Asynchronous Agents**: Support concurrent processing of multiple queries.  
- Modular Design: Allows swapping of search backends via configuration (`searcherCfg`).  
- Integration with LLMs: Supports models such as InternLM, GPT-4, and others through customizable model formats.  
The system uses FastAPI for the backend API and provides frontend options for user interaction.  

Key technical aspects:  
1. **Backend API**: Built with FastAPI, enabling RESTful endpoints for querying.  
2. **Frontend Interfaces**: Includes React, Gradi o, and Streamlit for diverse user experiences.  
3. **Search Engine Flexibility**: Configurable support for multiple search APIs (e.g., Google, Bing).  
4. **Environment Configuration**: Requires setup of API keys and search engine credentials.  

The system is designed for ease of deployment and extensibility, making it suitable for applications requiring intelligent search capabilities.  

---

## 🛠️ How toUse  
### 📦 Installation  
```bash  
git clonehttps://ghub.com/Inter nLM /MindSearch  
cd MindSe arch  
pip install-r requirements.txt  
```  

### 🧾 Setup Environment  
Rename `.env.exa mple` to `. env` and populate with necessary keys and configurations:  
``` bash  
mv . env.example . env  
# Edit .env with your API keys, model settings, etc.  
``` 

### 🔄 Start Backend API  
Run the FastAPI server with custom parameters:  
```
python -mmindsearch.app--lang en--model_form at internlm_serve r--search_eng ine DuckD uckGoSearch--asy
```
- Options:  
  - `-lang`: Model language (`en` or `cn`)  
  − `−model_format` : Model type (`internlm_se rver`, `g pt4`, etc.)  
  `−search_engine` : Choose from `Duc kDuckG oSearch`, `B ingSearch`, etc.  

### 💻 Run Frontend  
#### React Interface  
``` shell  
HOST="localhost"  
PORT= 80 02  
sed - i -r"s/target:\ \"/target: \"$ {HOST} :$ {PORT}\" /" frontend/Reac t/vite.c onfig.ts  
npm install  
npm start  
```  
#### Gradio Interface  
```

python frontend / mindsearc h_gradio . py  
`` `
#### Streamlit Interface  
` streamlit run front end / mindsearch_st ream lit . py `  

### 🔁 Change Search Engine  
Modify `search er_type` in `m indsearch / agent / __init__ . py` to switch between supported search APIs. Example:  
` searcher_type = 'BraveSearc h' `  

---

### 🤖 Interact with Backend Directly  
Use `backend_examp le.py` to send queries without frontend:  
`
python backend_ex amp le.py  
`  
Ensure the backend runs and environment variables are properly configured.  

---  

## ⛔ Debugging  
Debug locally using terminal mode:  
``
python - mmindsearch.ter minal  
``  

---

 ## 📜 Citation  
If you use this project in your work, please cite:  
 ```
 @article{ chen20 25mindsearch ,  
   title={ MindSearch:M imickingHuman MindsElic itsDeepAI S earcher },  
   author={ Chen, Z ehui and Li u, Ku ikun and W ang, Q iuchen and Liu, J iangning and Zh ang, Wenw ei and Chen,K ai and Zhao,F eng},  
   journal={ arX iv preprint a rxiv:  220720013 },  
  year= { 2 }  
 }
 ```