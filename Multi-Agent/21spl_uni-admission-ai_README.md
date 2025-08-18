<!-- Original Repository Metadata
Repository: 21spl/uni-admission-ai
URL: https://github.com/21spl/uni-admission-ai
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-07-31 15:27:14
-->

# 📌 University Admission AI System (0 stars)

## 🌐 Repository Link  
https:// github.com/ 22spl/ uni-admissions-ai  

## 🧩 Category  
**Primary category: Multi-agent Systems**  
- Multi-Agent Architecture with specialized AI agents performing distinct roles in the admission process  
- **Key evidence**: Explicit mention of "multi-agent" framework and list of AI agents (Document Validator, Shortlifter, etc.)  

## ✍️ Description  
This is a **StreamLit-based AI system** designed to automate and manage university admissions using a **Multi-Agent Framework**. The system provides both student and admin interfaces where students can upload documents and interact with AI agents, while administrators can review reports and manage the admissions database through a web interface. It leverages AI models like Gemini LLaMA via Lite LLm, Chroma DB for document management, and integrates with Google APIs for data handling and export.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔧 Method / Approach  
The system employs a **client-server architecture**, utilizing **StreamLite** as the front-end framework for user interaction. At its core lies a **multimodal AI agent architecture**, where different AI agents perform specific tasks such as document validation, candidate shortlisting, career counseling, loan eligibility checking, and admission decision-making. These agents operate within a shared knowledge base managed by **ChromaDB**, which indexes and retrieves relevant document content. The backend relies on **Gemmini LLM (via LiteLLm)** for natural language processing and reasoning capabilities. Integration with **Google APIs** allows for seamless document storage, retrieval, and report generation.

## 💡 How to use  
1. Clone the repository:  
   ```shell
   $ git clone git@github.com:21 spl/uni- admission- ai.git
    cd uni- admission - ai
   ```
   
2. Install dependencies:  
    Ensure Python  3 .11 .7 is installed, then run:  
     ```shell  
     $ pip install  - r requirements.txt  
     ```

3. Set up environment variables:  
      Create a `. env` file with the following contents:  
       ```env  
       GMAIL_USER = your_gmail @gmail.com  
       Gmail_PASS = your_ gmail_app_password  
       Gemini_API_KEY = your_gemini_ api_key  
       SERVICE_ACCOUNT_JSON = {"type":  "service account", ...}  
       ```

4. Run the application:  
        ```shell   
        streamlit run  app.py  
        ```

The application will launch in your browser at http://localhost : 85 01.

## ⚒️ Citation  
No citation information was provided in the repository.