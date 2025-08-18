<!-- Original Repository Metadata
Repository: llm-agents-for-smartcities-paper
URL: https://github.com/ITMO-NSS-team/llm-agents-for-smartcities-paper
Stars: 8
Language: Python
Description: Code and data for "LLM Agents for Smart City Management: Enhancing Decision Support through Multi-Agent AI Systems"
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 23:53:46
-->

# Llm Agents for smartcity management: enhancing decision support through multi-agent ai systems (0 stars)

## 🌐 Repository Link  
https:// github.com/itmo-nss-team/ llm-ag ents-for-sm artcities-paper  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent systems with Multiple AI entities Working Together  
- **evidence**: Found Keywords: multi agent, llm agents, smart cities, decision support  

## ✍️ Description  
This repository contains Code and Data for an LLM-Based City Management Research Project focused on developing Multi-Agent Systems to enhance decision support in Smart Cities. The project involves building and testing AI-powered applications that leverage Large Language Models (LLMs), Retrieval-Augmented Generation (RAG) Pipelines, and FastAPI for real-time querying and interaction. It includes Docker-based deployment, API testing, and integration with external endpoints for data retrieval and processing.  

## 💡 Paper Source  
No paper Source Mentioned  

## 🔧 Method/ Approach  
The project employs a combination of **Large Language Models**, **Retrieval-Augmentation Generation (RAg)**, and **FastAPI** to create an interactive AI system for SmartCity management. Key components include:  
- A **Dockerized Application** for deploying the Llm-based pipeline  
- Integration with External Endpoints for fetching city-specific data  
- An **API endpoint** for user queries using HTTP requests  
- Utilization of **ChromaDB** for managing embeddings and vector databases  
- Deployment via **Dokcer Compose** for running services like Chroma DB and the Embedding Model  

The system is designed to provide insights into urban challenges such as demographic development by leveraging natural language processing and contextual data from various sources.  

### Technical Architecture Overview:  
1. **Frontend**: FastAPI serves as the backend framework for handling HTTP requests and responses.  
2. **Backend**: LLMs and RAG Pipelines process user questions and generate context-aware answers.  
3. **Data Layer**: ChromaDb manages embeddings and allows efficient retrieval of relevant documents.  
4. **Deployment**: Docker containers ensure consistent and scalable execution across environments.  

The approach emphasizes modular design, scalability, and ease of deployment, making it suitable for real-world Smart City applications.  

---

## 🛠️ How to use  
To set up and run this project, follow these steps:  

### 1. Set Environment Variables  
Create the environment variable `$NSS\_NPA\_TOKEN` on the Server:  
```bash
export NSS_NP_A_TOKEN="your_token_here"
```

### 2. Pull Changes  
Navigate to the project directory and fetch updates:  
```
 cd /var /essdata /llm /project /BIAM -Urb  
 git checkout < required_branch >  
 git pull  
```

---

### 3. Create Configuration File  
Generate a `config .env` file at the root level with the following contents:  
 ```
 LLAMA_URL = < url >  
 LLAMA_FC_ URL = <url>  
 ENDPOINT_LISTING S_URL =<url>   
 ENDPOINT_CITY_ URL= <url >  
 ENDPORT_METRICS_ URL=<url>    
 ENDPOINT_PROV ISION_URL= < url>  
 ENDPONT_TABL ES_URL=<url >   
 ```

---

## 4. Rebuild Image & Run Container  
Stop and remove existing container:  
 ```bash
 docker container stop	llm_city _app-container  
 docker container rm	llm_cit y_app-container  
 ```

Build and run new container:  

```bash  
 docker build - t llm_c ity_app -- build-arg	NSS_NPA_TOKEN =$NSS_NP A_TOKEN - f docker / app / Dockerfile -- no-cache .  
 docker run - d -- restart always - p < port > :80 - - name llm_ci ty_app-container	llm_ci_ty_app  
 ``

---

## Testing the Pipeline  
### Terminal Request:  
Send a question to the API endpoint:  
 ``  
 curl - v POST http: //< ip >:< port >/question - H 'Content-type: application /json' - d '{"question body": "what are the Problems of demographic Development of st. petersburg ?"}'  
 ``  

### Browser Access:  
Open the Swagger UI documentation:  
 `http:// < ip >: < port >/docs /`  

### Check Logs:  
Monitor application logs:  
`docker logs - - follow -- timestamps llm _city_app-container`  

---

### Local Testing  
Run the server locally:  
``
 fastapi run ma in.py -- proxy-headers - - port 8 0  
 `` 

Local API test:  
 `
 curl -v POS T http:// 0. 0 .0 . 0 :8  0 /question -  H 'Conten t-Type: applicat ion/json'  -d '{ "ques tion_body":  "What  are the  problems  of demographic  developmen t of St.Petersburg?"}'
 `

---

### Running Chroma Db and Embedding Models  
Copy the `compose.yaml` file to the Server and execute:  
`
 docker compose up  
 `

## ✅ Citation  
No citation Provided