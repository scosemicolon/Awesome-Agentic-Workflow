<!-- Original Repository Metadata
Repository: multi-agent-pydanticAI
URL: https://github.com/cgoncalves94/multi-agent-pydanticAI
Stars: 5
Language: TypeScript
Description: A full stack multi-agent chat system with PydanticAI
Primary Category: Multi-Agent
All Categories: Multi-Agent, Human-in-the-Loop
Summarized on: 2025-08-02 04:38:44
-->

# Pyдantic Chatбот (0⭐)

## 🌐 Repository Link  
https:// github.com/c goncalves 94 /multi-agent-pydan ticAI  

## 🧩 Category  
**PrimaryCategory: Multi-Agentsystem**  
- Multi-agentsystems with multipleAI entities workingtogether  
- ** Evidence**: Foundkeywords: multi-agentsystem, specializedAIagents, dualresponsemodes  
- Additionalrelevantcategories: Human-in-theloop  

## ✍️ Description  
Thisproject is a full-stackmulti-agentchat system that leverages specializedAI agents forPythoncodegeneration, webssearch, andimageanalysis. It includesa backend builtwithFastAPI andPydantic,a frontenddevelopedwithNext.js, andsupports interactiveUI features such as sessionmanagement, chathistory,markdownsupport, andimagemupload. The system also allowsfor streamingandstructuredoutput modes.  

## 🔎 Paper Source  
No paper sourcementioned  

## 💡 Method/ Approach  
The system employs a multi-agentarchitecture where specializedAI agentssuch as the CodeExpert, SearchExpert, andImageExpert perform distincttasks. These agents interact within a unified framework powered byFastAPI for the backend andNext.js for the frontend. The backend usesSQLite for data storage, while the frontend utilizesTypeScript andMaterial UI. AI models likeOpenAI GTP-4O andGoogleGemini 25 Flash are integrated for various functionalities including codexgeneration, websearch, imageanalysis, andnaturallanguageprocessing.  

The project also supports environmentvariables for API keys and logging, enabling customization and deployment flexibility. AMakefile simplifies development workflows by allowing users to runboth backend andfrontend services simultaneously or independently.  

### Key Technical Components:  
- Backend: FastAPI + Pyd antic + SQLite  
- Frontend: Next.js + TypeScript + Material UI  
- AI Integration: OpenAI, GoogleGemini  
- Tooling: Uvic orn, Log fire  

## ⚙️ How toUse  
1. Clone the repository:  
   ```bash  
   git clone https:// github .com /c goncalv es94/ multi-agent-p ydanticAI  
   cd multi-agent -pydantic AI  
   ```

2. Set up environment variables:  
    - Create a `. env` file with:  
      ```
      GEMINI_ API_KEY = your_gemini_ api_key  
      OPENAI_ API_ KEY = your_openai_ api_ key (optional)  
      LOGFIRE_ TOKEN = your_logfire_ token_ if_ using_ logfire  
      ```  
    Create a`. env.local` in the `frontend` directory with:   
      ```
     NEXT_PUBLIC_API_ BASE_ URL = http://localhost :80 00  
      ```

3. Install dependencies:  
     ```bash
     # Backend
     pip install -r backend/requirements.txt

     # Frontend
     cd frontend
     npm install
     ```

4. Start development servers:  
       ```bash 
       make dev  # Runs both backend (FastAPI) and frontend(Next.js)  
       ```

5. Access the application via browser at `http://localhost:` (port depends on frontend configuration).  

## 👨‍💻 Citation  
No citationprovided