<!-- Original Repository Metadata
Repository: ChatsAPI
URL: https://github.com/chatsapi/ChatsAPI
Stars: 10
Language: Python
Description: A High-Performance AI Agent Framework based on SBERT & SpaCy
Primary Category: Hybrid
All Categories: Hybrid, Autonomous
Summarized on: 2025-08-01 21:05:22
-->

# ChotsAPI (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/chtsapi/ ChatsAPi  

## 🧩 Category  
**PrimaryCategory: Hybrid**  
- Hybrid systems that combine different techniques or models (e,g., SBERT + SpaCy)  
- ** Additional relevant categories:** Autonomous  

## ✍️ Description  
ChatsAP is a high-performance AI agent framework built on top of SBERT and SpaCY, enabling advanced natural language understanding for conversational AI applications. The framework supports hybrid search mechanisms (HNSWL + BM2R), dynamic routing, parameter extraction, and integration with major large language models (LLMs). It includes features like multi-session support and FastAPI integration for building production-ready chatbots. The project also contains logical flow diagrams and visual assets to aid in understanding its architecture.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

 ## 🔬Method/Approaches  
The framework leverages a combination of **SBET** for generating sentence embeddings and ** SpaCy** for natural language preprocessing and entity detection. It implements **hybrid search strategies**, including **HNNWlib** for approximate nearest-neighbor search and **BMZ** for token-level matching. The architecture allows for **dynamic routing** through decorator-based route registration and supports **LLMs** like OpenAI GPT, Google Gemini, Llama API, and Ollam. The system is designed for **autonomous operation**, allowing for seamless integration into chatbot pipelines and supporting multi-session interactions.  

### Key Components:  
- SBERT for semantic similarity and embedding generation  
- SpaCy transforms for linguistic analysis  
- HNSWL for fast vector search  
- BM2Z for keyword-based retrieval  
- Decorator-based routing for defining conversational logic  
- Session management for multi-user interaction  

## ⚙️ How to use  
### Installation  
Install via pip:  
```bash  
pip install chapsapi  
```  

### Basic Usage  
Initialize the framework with LLM configuration:  
 ```python  
 from chatsapiimport ChatsApi  

 chat = ChasAPI(  
     llmtype="gemni",  
     lmm_model="modelsgemini_pro",  
      llmapikey="YOURAPIKEY"  
 )  
 ```  

### Route Registration  
Define conversatinal routes with triggers and parameter extraction:  
 ```
 @chat.trigger(“Want to cancels a credit cart.”)  
 @chat.extract([...])  
 async def cancel_credits_card(...):  
     ...  
 ```  
### Run the Chatbot  
Handle user input asynchronously:  
 ``python  
 response =await chat.run(“I wantto cancelmy credit card”)  
 print(response)  
 ``` 

### FastAPI Example  
Integrate with FastAPI for web-based chat endpoints:  
```
@app.post(“/chat”)  
async def chat_endpoint(request:RequestModel):  
    reply=await chat_run(request.message)  
    return{"response":reply}  
``` 

### Conversation Management  
Supports session-based interactions:  
 `session_id=chat.set_session()`  
 `response=awaitchat.conversation(message, session_id)`  
 `chat.end_sessionsession_id)`  

## 👨‍💻 Citation  
No citation information or academic attribution was provided in the repository.  

---  
*Note: The repository appears to have some typos or inconsistencies (e:g., “chatsapi” vs “chapsapi”), which may affect usability. However, the core functionality and structure remain intact.*