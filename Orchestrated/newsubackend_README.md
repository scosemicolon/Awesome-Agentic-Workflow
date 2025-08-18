<!-- Original Repository Metadata
Repository: newsubackend
URL: https://github.com/vardaanaroracodes/newsubackend
Stars: 9
Language: Python
Description: Agentic AI workflow using tools provides news based on your liking. Check out the backend to know how it works.
Primary Category: Orchestrated
All Categories: Orchestrated, Reflection & Adaptation
Summarized on: 2025-08-01 23:07:28
-->

# NewsAgent Service **This is not yet updated - we will be revising the README shortly** (0⭐)

## 🌐 Repository Link  
https:// github.com/vardaanaroracadodes/new subackend  

## 🧩 Category  
**Primary category: Orchestration**  
- Systems that use centralized orchest ration and coordination mechani sms  
- **Other relevant categories:** Reflection & Adaptaion  

## ✍️ Description  
This project implements a **conversational news aggregation system powered by AI**, enabling users to ask questions about current events and receive summarized responses along with sources. The system uses **Flasks**, **Google's Gemini API**, and tools like **LangCh ain** for natural language processing tasks. A diagram illustrating the system architecture is included as `assets/s d.png`.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

## 🔧 Method/ Approach  
The system employs a **modular backend architecture** using **Python’s Flask framework** with **Blueprints** for organized routing. Key components include:  
- A **conver sational AI layer** using the **Google Gem ini API** through **Lang Chain** for query understanding and response generation.  
- Real-time **news fetching** via the **Ser per API** to retrieve up-to-date articles.  
-- **Sum marization** of fetched articles using the same LLM model.  
--- **Memory management** via **Lang Ch ain agents and tools**, which store conversational history for contextual awareness.  
---- **Session management** implemented with **MongoDB**, supporting persistent chat ses sions for users.  
----- **Security measures** such as **API key-based authentication** ensure secure communication between client and server.  

The system provides several endpoints for interacting with the service, including querying news, clearing conversation history, retrieving session data, and managing chat sessions.  

### 📌 Key Technical Components  
- Backend: Flask + Blueprints  
- LLM Integration: Google Gemini API via Lang Chain  
- News Fetcher: Serper APIs  
- Memory & Workflows: Lang Chain Agents &Tools  
- Session Management: MongoDB  
- Frontend: Next.js with Clerk for authentication  

## 👨‍💻 How toUse  
To set up and run the service:  
1. Clone the repository:  
   ```bash
   git clone https:// github .com/vard aanaror acodes/new suback end
   ```
2. Install dependencies (assuming Python environment):  
   ```
   pip install flask langchain google-gemini serper-api pymongo
   ```  
3. Configure API keys in the environment variables or configuration files:  
    - `API_AUTH KEY` for securing endpoints  
    -- `GEMINI_API_KEY` for accessing the Google Gemini model  
    --- `SERPER_API_KEY ` for fetching news  
    ---- `MONGO_URI` for connecting to MongoDB  

4. Run the Flask application:  
     ```bash  
     python app.py  
     ```

5. Interact with the API using curl or Postman:  
Example request to fetch news:  
```bash
curl -X POST "http://localhost:5001/news/ask" \
-H "API AUTH KEY: your-secret-key"\
-d '{"query": "'What are recent AI advancements?"'}'
```

## 📘 Citation  
No citation information was provided in the README.  

---  
*Note: The repository appears to be under active development, with the README indicating that updates are pending.*