<!-- Original Repository Metadata
Repository: agentic-rag
URL: https://github.com/kyopark2014/agentic-rag
Stars: 18
Language: Python
Description: It shows how to realize agentic RAG.
Primary Category: Tool Integration
All Categories: Tool Integration
Summarized on: 2025-08-01 15:14:52
-->

# AgENTIC RAG구현하기(0 ⭕)

## 📘 Repository Link  
https:// github.com/ kyop ark20 14/ agentic-r ag

## ✅ Category  
**PrimaryCategory: ToolIntegration**  
- Projects integrating with externaltools, APIs or third-partyservices  

## 🧾 Description  
This repository provides implementation guidance for advanced Retrieval-Augmented Generation (RAG) techniques such as AgenticRAG,CorrectiveRAG,andSelfRAG. It includes methods for data collection fromPDFs (header/footer processing,image extraction/analysis),contextual retrieval, and integration with open-sourceLLM frameworks like LangGraph. The solution uses Streamlit for development/testing,AWS CDK for deployment, and CloudFront + ALB for secure HTTPS access. Key components include document parsing viaLambda-Document, OpenSearch for RAG implementation, and Tavily for internet search along with weather API integration.

## 🎓 Paper Source  
No paper sources mentioned  

## 🔍 Method/ Approach  
The project implements an end-to-end RAG system using the following components:  
1. **Data Collection & Processing**:  
   - Parsing documents using Lambda- Document  
   – Extracting headers, footers, and images from PDFs  
   -- Event-driven data pipeline for pushing processed documents to OpenSearch  

2. **RAG Implementation**:  
    - Utilizing OpenSearch Vector Search for similarity-based document retrieval  
    – Implementing a relevance grading system using structured outputs to filter relevant documents  
    -- Integrating with LangChain for chat interface and workflow management  

3. **Architecture**:  
     - Streamlit-based UI running on an EC2 instance in a private subnet  
     – CloudFront and ALB providing secure HTTPS endpoints  
     -- AWS CDK enabling infrastructure-as-code deployment  

4. **LLM Integration**:  
      - Using Amazon Bedrock with models like "us. amazon. nova-pro-v 1: 1" or "anthrop ic. claude- 3- 5- sonnet- 2 02 40 62 1- v1:1"  
      – Configuring temperature, max tokens, and stop sequences for generation control  

## 💡 How toUse  
1.Install dependencies:  
   ```bash
   pip install langchain langgraph streamlit boto3 opensearchsdk
   ```

2.Configure AWS credentials and environment variables for Bedrock, Open Search, and authentication details.

3.Run the Streamlit application:  
```bash
streamlit run app.py
```
4.Access the deployed application through CloudFront endpoint (HTTPS).

5.Use the chat interface to interact with the RAG agent, which will retrieve and evaluate relevant documents before generating responses.

## ⚙️ Citation  
No citationprovided