<!-- Original Repository Metadata
Repository: SqlBIAgent
URL: https://github.com/claudiocmm/SqlBIAgent
Stars: 9
Language: Python
Description: SQL BI Agent is a Streamlit app that allows users to ask natural language questions about their BigQuery data and instantly receive SQL queries with visualizations. It uses LangGraph workflows, LLM-based query generation, and automatic validation to ensure accurate results.
Primary Category: Autonomous
All Categories: Autonomous, Human-in-the-Loop
Summarized on: 2025-08-01 22:23:57
-->

# SQL Bi Agent (10 ⭐) 

## 🔖 Repository Link  
https:// github.com/cl audiocmm /SqlB IA gent

## ✅ Category  
**Primary category: Autonomous**  
- Fully automated systems capable self-operation  
- ** Evidence:** Found keywords like "automatic" and "instantly"  
- Additional relevant categories: Human-in-The-Loop  

## 📘 Description  
SQL BI agent is a streamlit application allowing users to pose natural language queries about their bigquery data and receive immediate sql queries with interactive visualizations it utilizes langgraph workflows llm-based query creation and automatic query validation to guarantee precise outcomes  

## 🔍 Paper Source  
No paper sources mentioned  

## 💡 Method/ Approach  
The system employs a combination of langgraph workflow orchestration, large language model (llm)-driven query generation and bigquery dry-run execution for validation. Key components include:  
- Natural language processing to convert user input into executable sql queries  
- Automated validation through bigquery's dry-run feature  
- Generation of python-based visualization scripts  
- Integration with google cloud platform via gcp sdk and big query api  
- Streamlit frontend for user interaction and result display  

## ⚙️ How to use  
### Installation  
1. clone the repository:  
   ``` bash  
   git.clone https:// github .com /claudioc mm /SqlBIAgent  
   cd.SqlBIA gent  
   ```
   
2. create and activate virtual environment:  
    ``` bash
    python - m venv ven v  
    source v env /bin /activate  (on windows: v env \Scripts\ activate)
    ```
    
3. install dependencies:  
     ``` bash 
     pip install --requirement requirements.txt 
     ```
     
4. authenticate google cloud:  
      ``` bash   
      gcloud.auth.application-default.login  
      ```
      
5. run the streamlit app:  
       ``` bash    
       streamlit.run streamlit .py  
       ```

### Usage  
1.enter natural language question e.g. "show sales trends per month"  
2.click "run" button  
3.system performs:  
  - retrieves schema from relevant tables  
  – generates sql query using llm  
  — validates and executes query in bigquery  
  • creates data visualization  
4.view results in streamlit ui  

## ✍️ Citation  
No citation information provided