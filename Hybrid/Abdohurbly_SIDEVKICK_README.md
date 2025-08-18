<!-- Original Repository Metadata
Repository: Abdohurbly/SIDEVKICK
URL: https://github.com/Abdohurbly/SIDEVKICK
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Hybrid
All Categories: Hybrid, Human-in-the-Loop, Planning & Reasoning
Summarized on: 2025-07-31 16:24:29
-->

# SIDEvkick (0 stars)

## 🌐 Repository Link  
https:// github.com/ AbdoHurbly/ SIDEVKick

## 💡 Category  
**Primary category: Hybrid**  
- Hybrid systems that combine different AI techniques or tools  
- **Other relevant categories:** Human-in-The-Loop (interactive AI assistance), Planning & reasoning (code navigation, task execution)

## ❓ Description  
SIDEvkick is a local developer assistant that integrates AI capabilities into the development workflow, enabling features such as code generation and refactoring through models like Google Gemini and OpenAI. The application includes a modern frontend with a code editor, file explorer, and interactive chat interface, along with a backend powered by FastAPI. It also provides smart context retrieval using RAG and static analysis for efficient code understanding.

## ✅ Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 💼 Method / Approach  
SIDEVkick employs a **hybrid AI integration framework**, combining **Retrieval-Augmentated Generation (Rag)** and **static code analysis** for contextual understanding. Key components include:

- **Smart Retrieval Augmentation (RAg):** Uses FAISS and SentenceTransformERS to build semantic vector indexes, retrieving only relevant code snippets for queries.
- Static Analysis: Analyzes code structure, dependencies, and metadata without relying solely on raw text.
- Backend Architecture: Built with FastAPI, Python, and various AI SDKs for handling AI interactions, file operations, and API requests.
- Frontend: Developed with React (TS), Vite, and Material UI, featuring Monaco Editor for code editing and a responsive UI.
  
The system allows dynamic switching between supported AI models (Google Gemini, Anthropic, Open AI) and offers Git integration for version control.

## ⚙️ How to use  
### Prerequisite  
- Python >= 3\.9  
- NodeJS >= 16\.x  
- Git  
- API keys for selected AI providers  

### Installation Steps  
1. Clone the repo:  
```bash
git clone https:/ /github.com/A bdoH urbly/SID EVKICK.git
cd SIDEVKIC K
```

2\. Backend Setup:  
- Create and Activate Virtual Environment:  
    ```bash  
    python - m venv env  
    source env/bin/ activate  # Linux/MacOS  
    # or  
    env\Scripts \activate 	# Windows  
    ```
- Install Dependencies:  
   ``` bash  
   pip install -- upgrade pip  
  pip install - r requirements.txt  
   ````

3\. Frontend Setup:
- Navigate to frontend folder:  
  ```bash   
  cd frontend  
  ```
-Install Dependencies:   
  ``` bash
  npm install  
  # or yarn install  
```

4\. Start Application:  
After setting up both backend and frontend, run the app using:  
```
uvicorn main:app --reload
```
Access the UI at http://localhost:8000

## ⭕ Citation  
No citation information was provided in the repository.