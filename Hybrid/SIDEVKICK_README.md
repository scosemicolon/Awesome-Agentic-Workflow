<!-- Original Repository Metadata
Repository: SIDEVKICK
URL: https://github.com/Abdohurbly/SIDEVKICK
Stars: 9
Language: Python
Description: SIDEVKICK is a tool designed to assist developers by integrating AI capabilities directly into their local development workflow. It helps with tasks like code editing, refactoring, generation, explanation, and more, using the GenAI models of your choice.
Primary Category: Hybrid
All Categories: Hybrid, Human-in-the-Loop, Planning & Reasoning
Summarized on: 2025-08-01 23:03:21
-->

# SIDEvkick (0⭐)

## 🌐 Repository Link  
https:// github.com/ AbdoHurbly/ SIDEVKick

## 💡 Category  
**Primary category: Hybrid**  
- Hybrid systems that combine different AI techniques or tools  
- **Other relevant categories:** Human-in-The-Loop (interactive AI assistance), Planning & reasoning (code navigation, context understanding)

## ❓ Description  
SIDEvkick is a local developer assistant that integrates AI capabilities into the development workflow, enabling features such as code generation and refactoring using GenAI. The tool provides an interactive chat interface, an embedded code editor, and smart context retrieval through both RAG and static analysis. It includes a modern frontend built on React and TypeScript, along with a backend powered by FastAPI and various AI SDKs.

## ✍️ Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 💼 Method / Approach  
SIDEVKick employs a **hybrid AI approach**, combining **Retrieval-Augmentated Generation (Rag)** with **static code analysis** for contextual understanding. Key components include:

- **Smart Context System**: Uses FAISS and SentenceTransformERS for embedding-based retrieval of relevant code snippets.
- AI Model Integration: Supports Google Gemini (`gemini-*`), Anthropy Claude (`claude-*` ), and OpenAI GPT models (including future versions).
- **Human-in-the-loop interaction**: Developers interact with AI through a chat interface to request code assistance.
- Backend Architecture: Built with FastAPI, Python, and various SDKs for handling AI requests and file management.
- Frontend: Developed with React, TypeScript, and Material UI, featuring a Monaco Editor for inline code editing.

## ⚙️ How to use  
### Prerequisite  
- Python >= 3\.9  
- NodeJS >= 16\.x  
- Git  
- API keys for selected AI providers  

### Installation Steps  
1. Clone the repository:
```bash
git clone https:/ /github.com /Abd ohurbly /SIDE VKICK .git
cd SIDEVKIC K
```

2\. Backend Setup:
``` bash
python -mvenv venv  
source venv /bin /activate (Linux/Mac) OR venv \Scripts \activate (Windows)  
pip install - r requirements.txt  
```

3\. Frontend Setup:
```
cd frontend  
npm install (or use yarn install)  
cd ..  
```
4\. Run the app:
``` 
uvicorn main:app --reload (backend)  
npm run dev (frontend)  
``

## ✅ Citation  
No citation information was provided in the repository.