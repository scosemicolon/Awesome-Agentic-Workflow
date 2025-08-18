<!-- Original Repository Metadata
Repository: Anirudh-Aravind/N8N-SQL-Agent
URL: https://github.com/Anirudh-Aravind/N8N-SQL-Agent
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 18:00:08
-->

# N八N SQLAgent - OnlineShop Data QueryGenerator (0⭐)

## ✉️ Repository Link  
https:// github.com/ Anir udh-Ara vind/N8 N-SQL-A gent  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✅ Description  
ThisprojectisalocalimplementationofanAI-poweredSQLquerygeneratorusingN8NatandLangChain.TheworkflowgeneratesSQLqueriesforanonlineshopdatabase,usingalocallycachedschemafileforimprovedperformance.Itfeaturesa chatinterfaceallowingusers to ask natural language questions about the database, which are then translated into SQL queries by an AI agent powered by Groq. The system caches the database schema during initialization and uses it for subsequent queries, reducing latency and improving efficiency. A screenshot is included showing the UI of the application.  

## ❓PaperSource  
No papersource mentioned  

## 🔧 Method/ Approach  
The system employs a combination of N8n workflow automation, LangChain integration, and Groq's large language model (LLM) for natural language processing. Key components include:  
- **SchemaCaching**: During first-time setup, the workflow extracts the full database schema from a local MySQL instance and stores it as a local JSON file.  
- AIQueryGeneration: Using Groq’s LLM, the system translates user queries into SQL statements based on the cached database structure.  
 - **ExecutionPipeline**: Generated SQL queries are executed against the live database, and results are returned in a formatted manner.  
  - **Non-SQLQueries**: For questions that do not require SQL execution, the AI provides direct answers based on its knowledge of the schema.  
The architecture leverages N8.n’s node-based workflow system to orchestrate these processes.  

 ## 🚁 How toUse  
### 📁 Prerequisites  
1. Install Node.js and npm  
2. Set up a localMySQLserver  
3. Create a free N8.N account  
4. Obtain a free GroqAPIkey  
5. Prepare the online shops dataset from Kaggl  

### 🧰 SetupSteps  
1.Install N8 n globally:  
```bash  
npm installn8nglobally  
n8nn  
```  
2.AccessN8n at http://localhost :56 78  

3.DatabaseSetup:  
   - Download the dataset from [Kagg le](https ://www.kagg le.com/dataset/mar tha dimgba/onlin e-sho p-2 02 4?resour ce=down load)  
   4.ImportdataintoMySQL  
   .ConfigureMySQLconnectioninN8 n:  
      - Host : localhost  
      Database: onlin e_sho p  
      Username: y our_ username  
      Password: y ou r_p ass word  

4.GroqAPISetup:   
   - Register on [Gro q](https: //groq.c om)  
    - Generate an API key  
   Add the key to the N8 N workflow  

5.WorkflowSetup:    
   - Downlo ad the workflowJSONfile  
   In N 8n: Go t o Workflo ws → Imp ortFromFile  
   Uplo ad th e JSON file  
   Config ure cred entials:  
       - Mysq l connectio n  
       GroqAP I key  
Run the initial schem a extr action workflow  
Start using the ch at interface!  

### 💬 UsageExamples  
Try these example queries:  
1."Whichproducthas thehighestnumberoforders?"  
2."Listallcustomersfromaspecificcountry"  
3."Whatarethedifferentproductcategories?"  
4."Showmetherelationshipbetweenordersandcustomers"  

## ⚙️ Citation  
No citationprovided  

## 👨‍💻 Additional Notes  
- The project is completely fre e, utilizing open-source tools like N8,n, MySQL, and the Groq free tier.  
-The workflow is distributed as a downloadable JSON file, making it easy to import into any N8,N instance.  
-Troubleshooting guidance is provided for common issues such as schema caching failures, connection problems, and API configuration errors.