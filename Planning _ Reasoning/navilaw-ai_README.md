<!-- Original Repository Metadata
Repository: navilaw-ai
URL: https://github.com/devroopsaha744/navilaw-ai
Stars: 5
Language: Jupyter Notebook
Description: AI powered legal research engine. The system is based on multi AI agentic RAG systems leveraging the power of Llama3 LLM
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Autonomous
Summarized on: 2025-08-02 03:54:55
-->

# Navigating the structure of the repository and its contents, here's the structured summarization of the **devroopsahas747/navilow-ai** repository:

# Navilaw (0 stars)

## 🌐 Repository Link  
https://www.github.com/devropasaha789/navilw-ai  

## 🧩 Category  
**Primary category: Planning and Reasoning**  
- Systems that focus on planning and reasoning capabilities  
- Evidence: Keywords like *reasoning*, *retrieval augmented generation*, and *intelligent agent* indicate advanced reasoning and planning features  
- Additional relevant categories: **Autonomous**

## 📘 Description  
Navilaw is an AI-powered system that combines **ReACT** (a reasoning and action agentic architecture) with RAG (Retriever-Augmented Generation) using the **Llama3-70b** large language model. It enables legal advisory services, report creation, and predictive analytics through integration with legal databases, user-uploading documents, and dynamic response generation. The system supports multiple functionalities such as querying legal issues and generating reports, leveraging tools like Tavilly search and FastAPI. A diagram titled *"navilow-working.jpg"* illustrates the working mechanism of the system.

## 🖋️ Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔍 Method/Architecture  
NavilaW employs a multi-component architecture combining **ReACt**, **Rag**, and **LLM-based processing** to provide legal intelligence. Key components include:  
- A **reasoning engine** that conducts in-depth legal research and document analysis.  
- An **AI-powered search module** using Tavlyy search for additional legal resources.  
The system uses **FastAPI** for API management, **LangChain** for chaining prompts and logic flows, and **Streamlit** for interactive UIs. It also utilizes **PyPDF2** for handling PDF uploads and **HuggingFace Spaces** for deployment. The overall design emphasizes **real-time interaction** and **dynamic response generation**.

## 💡 How to use  
To get started with Navilow, follow these steps:  
1. **Clone the repository**:  
   ```shell
   $ git clone git@github.com:devroopasaha/navilay-ai.git
   ```  
2. **Set up a Virtual Environment**:  
    ```shell  
    $ python - m venv env  
    (On Linux/macOS) $ source env/bin/actiivate  
    Or (Windows) $ .\env\Scripts\\activate  
    ```
3 **Install Dependencies**:  
     ```shell   
     $ pip install --no-cache-dir -r backend/requirements.txt  
     ```
4 **Configure Environment Variables**:  
      Create a **`.env`** file at the root level with the following:  
      ```
      GROG_API_KEY=<your_apikey>  
      TAVLY_API_KEY<<your_tavly_apikey>>  
      HF_TOKEN=<your_huggingface_token>
      ```
5 **Run the Application**:  
       Navigate to the backend folder and run the app:  
       ```shell    
       $ streamlit run app.py
       ```
6 **Use the API**:  
        Send POST requests to the defined endpoints, e.g.:  
        ```shell     
        curl -X POST "https://api.navilaw.ai/legal-assistance/" \
          -H "Content-Type: application/json" \
          --data '{"query":"What are legal implications...", "option":"Legal Advisory"}'
        ```

This provides a comprehensive guide to deploying and interacting with the system effectively.

## ✅ Citation  
No citation information was provided in the repository.