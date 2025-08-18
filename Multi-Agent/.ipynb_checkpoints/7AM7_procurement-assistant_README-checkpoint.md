<!-- Original Repository Metadata
Repository: 7AM7/procurement-assistant
URL: https://github.com/7AM7/procurement-assistant
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-07-31 15:39:57
-->

# Multi Agent ProcurementAssistant for Real Time Data Insights(0 ⚪)

## 🌐 Repository Link  
https:// github.com/ 7 AM7 / procurement-assistant  

## 🧩 Category  
**Primary category: Multi Agent**  
- Multi agent systems with several AI entities collaborating  
- ** Evidence:** Found keywords like "multi-agent" in the title and throughout the documentation  

## ✍️ Description  
This project develops an intelligent procurement assistant that leverages multi-agent systems to provide real-time insights from procurement datasets. It enables users to query procurement data and retrieve insights such as total order volume, peak spending quarters, and frequent purchases. The solution integrates various technologies like Python, FastAPI, LangChain, FAISS, and Streamlit to build a scalable and interactive assistant.  

## 💡 Paper Source  
No paper sources mentioned  

## 🔧 Method/ Approach  
The system employs a **multi-agent architecture**, where different agents handle specific tasks such as data ingestion, natural language processing, query execution, and visualization. Key components include:  

- **ETT (Extract, Transform, Load)**: Processes procurement data from a Kaggle dataset, creates embeddings using FAISS for fast retrieval, and stores results in MongoDB.  
- Natural Language Processing (NLP): Utilizes **Langchain** to integrate Large Language Models (LLMs) for querying and responding to user requests.  
The assistant uses **Fast API** to expose endpoints for interacting with the system, while **StreamLit** provides a simple UI for end-users.  

The overall architecture consists of three main parts:  
1. ETL for data preparation  
2. Backend logic for query processing  
3. Frontend interface for user interaction  

## ⚙️ How to use  
### Prerequisite  
- Docker and Docker compose  
- Python 3\.10  
- Running MongoDB instance  

### Steps to Run  
#### Option ₁: Run Via Docker Compos  
1\. Navigate to ETL directory:  
```bash  
cd components / etl  
```  
2\. Start ETL Service:  
```
 docker-compose up  
```  

#### Option₂: Run Localy  
1\.. Ensure MongoDB is running:  
 ```
 docker run - d -- name mongodb - p 2 7 0 1 7 : 26717 mong o  
 ```  
2\.. Execute ETL Script:  
 ```bash  
 python3 src / main.py  
 ```  

### Backend & Frontend Setup  
1.\. Copy `. env` file:  
 ``  
 cp . env.example . env  
 ```   
2\. Update `. env ` with your config  
3\. Start Services:  
 `docker-compose u p`  
4\. Access UI:  
 http:// localhost:8 08 1 /  

## ❓ Citation  
No citation information provided