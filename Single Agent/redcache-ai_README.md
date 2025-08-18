<!-- Original Repository Metadata
Repository: redcache-ai
URL: https://github.com/chisasaw/redcache-ai
Stars: 183
Language: Python
Description: A memory framework for Large Language Models and Agents.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 00:59:03
-->

# Get.all.memories (0⭐)

## 🌐 Repository Link  
https:// github.com/chisosaw/redcace-ai  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## 💡 Description  
RedCache.ai is amemoryframeworkforLargeLanguageModelsandAgents, allowingdevelopers tobuiltapplicationsrangefromAI-powereddatingappstohealthcarediagnosticplatforms. ItprovidesdynamicmemorymanagementwithsupportforbothdiskandSQLitestoragewithLLMintegrationviaOpenAI. Theprojectincludescodeexamplesforstoring,retrieving,updating,deleting,memories,andsupportingLLMsformemoryenhancement.  

## 🔍 PaperSource  
No papersourcementioned  

## ⚙️ Method/ Approach  
Redcache.ai uses a memory management system that allows storing, retrieving, updating, and deleting memories associated with specific users. It supports two storage backends: **DiskStorage** and **SQLiteStorage**, providing flexibility in data persistence. The framework integrates with **OpenAI** via an API key, enabling enhancement of stored memories using large language models (LLMs). The core functionality includes:  
- **Memory Storage**: Text-based memories with metadata and vector representations.  
- Search capabilities based on keywords.  
-Learning and enhancement through LLM integration.  
-The system is built with Python and leverages standard libraries for storage and API interactions.  

### Key Technical Components:  
1. **Storage Backend**: Disk or SQLite for persistent memory storage.  
2. **Metadata Handling**: Each memory entry contains metadata such as category and user ID.  
3. **Vector Representation**: Memories include vector embeddings for similarity search.  
4. **LLM Integration**: Uses OpenAI APIs for memory enhancement and summarization.  

---

## 🛠️ How toUse  
### Installation  
```bash
pip installredcache- ai
```

### Initialization  
Choose between disk or SQLite storage:  
```python  
from redcace_ai.storageimport DiskStorage  
storage =DiskStorage()  
```

Or for SQLite:  
 ```python  
 from redcache_ ai.storage import SQLiteStorage  
 storage = SQLiteStroage(db_path= 'my_cache .db')  
 ```

### Store Memory  
```pytho  
memory_cache= storage.add( "Englandisnicecountry",user_id=" James", metadata={ "category":"facts"})  
```
### Retrieve Memories  
``` python  
memories= storage(user_i d="James ")  
```.

### Search Memories  
 ``` python  
 results= storage.search( "country", us er_id="Jame s",num_results= 1)  
 ```.  

### Update Memory  
 ``` pytho n  
 updated_memory= storage.update( "7b bfbcbfd a9e..."," England is a beautif ul country",user_i d= "James")  
 ```.

### Delete Memory  
`storage.delete( "id", user_i d)`  

### Delete All Memories  
` storage.delete_all( user_id)`  

#### LLM Integration  
Set OpenAI API key:  
 `set_openapi_api_key( "your-openapi-api-key")`  

Initialize RedCache:  
`redcache= RedCache. from_config(load_config())`  

Enhance memory:  
``redcache.enhcance_memory( "text", user_ id, category)`  

Generate summary:  
 ```
 redcache.generat_summar y(user_id)  
 ```  

---

### Example Output  
```json  
{  
    "Id": "uuid",  
   "text": "content",  
"metadata": { "category" : "facts" },  
"vector": [...],  
}  
```  

---

 ## 📜 Citation  
No citationprovided