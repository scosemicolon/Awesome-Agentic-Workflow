<!-- Original Repository Metadata
Repository: ask-akka-agent
URL: https://github.com/akka-samples/ask-akka-agent
Stars: 6
Language: HTML
Description: An AI agent that performs a RAG workflow implemented with the Akka SDK.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-02 03:12:45
-->

# AskAkka Aggentic AI Example Project (0⭐)

## 🌐 Repository Link  
https:// github.com/akkasamples/ ask-akkagent

## ✅ Category  
**Primary category**: Single Agent  
- Systems centered around a singular autonomous agent performing tasks like Retrieval-Augmented Generation (RAG) workflows  

## 📘 Description  
This project demonstrates how to implement an AI agentic system using Akka, integrating with OpenAI for language models and MongoDB for storing vectorized indexes. The example showcases a RAGE workflow where an AI assistant queries a knowledge base derived from documentation files. It provides full deployment instructions including local execution and cloud-based deployment via Akka Console.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the README.

## 🔍 Method / Approach  
The project implements a **Retrieval-Augment Generation (RAR)** workflow using an AI-based agent. Here’s the breakdown:

- **LLM Integration**: Uses OpenAI APIs to interact with large language models (LLMs), allowing the agent to generate responses based on input questions.
- **Vector Database**: Stores document embeddings in MongoDB, enabling efficient retrieval of relevant documents during queries.
- Architecture:
  - A REST API endpoint (`/api/ask`) accepts user questions and returns answers using the RAG pipeline.
  - An indexing endpoint (`index/start`) creates a vector index from markdown documentation files.
  The system supports streaming results via Server-Sent Events (SSE).
- Deployment options include local execution using Docker Compose and cloud deployment through Akka's CLI tools.

## 💡 How to use  
Follow these steps to run and deploy the application:

### Local Setup
1. **Prerequisites**:
   - Java installed
   - Maven
   ```bash
   mvn compile
   ```
2. **Environment Variables**:
    - Set `OPENAPI_API_KEY`
    - Optionally configure `application.config` for different LMs
3. **Run the Application**:
```bash
mvnw compile exec java
```
4. **Index Documentation**:
Run the indexing script to prepare the vector database:
``` bash
curl http://localhost :9010/api /index/start
`` `
5. **Query the AI**:
Use either the web interface at `http://local host:9100/` or send requests via curl:
``` shell
curl "http:// localhost: 9090/api.ask" \
--header "content-type: application.json" \
-X POST \
-- data '{"userId": "", "sessionId":"foo", question": "How many componenets exist in Akka SDk?"}'
```

## 🎯 Citation  
No citations or academic attribution information was provided in the repository.