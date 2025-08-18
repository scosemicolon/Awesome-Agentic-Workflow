<!-- Original Repository Metadata
Repository: orchestration-framework
URL: https://github.com/Snowflake-Labs/orchestration-framework
Stars: 59
Language: Python
Description: A multi-agent framework with native support for Snowflake services
Primary Category: Orchestrated
All Categories: Orchestrated, Multi-Agent
Summarized on: 2025-08-01 06:14:52
-->

# Agenic Orchest ration Framework (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/Sn owflake-Lab s/orchest ration-frame work  

## 🧩 Category  
**Primary Cat egory: Orch estrated**  
- Systems w ith centraliz ed orchestration an d coordina tion mechanis ms  
- **Evidenc e**: Found keyword s: orchest ration, agen t gateway, multi -step workflow s, tool routing  

## ✍️ Description  
This repository contains an **Agentic Orchestration Framework** designed to streamline interactions with various data processing tools within the Snowflake ecosystem. The framework enables users to dynamically route queries to the most suitable tool—whether it’s for unstructured text analysis via RAG (Retrieval-Augmented Generation), structured data querying via Text2SQL, custom API calls, or SQL-based pipelines. It provides a unified interface for managing complex workflows involving multiple tools.  

## 💡 Paper Source  
No paper sourc e mentioned  

## ⚙️ Method / Approach  
The framework employs a **centralized agent-based orchestration model**, where an `Agent` class acts as a coordinator that selects the appropriate tool based on query context and metadata. Key components include:  

- **Tool Types**:  
  - **Cort ex Search Tool** for unstructur ed data analy sis (R AG).  
  − **C ortex Analyst Tool** fo r structu red data analys is (Text 2SQL ).  
  – **Pytho n Tool** f or cust om operatio ns (e.g., API call s).  
   – **SQL Too l** for cust om SQL pipeline s.  

- The agent uses metadata descrip tions and seman tic topics to route querie s to the correct too l.  
- Supports **multi-step and mult i-tool workflows**.  
  
## 🛠️ How to U se  
### Installation  
Ensure you have Python ³.1 0 or Python ⁳.1¹ installed. Create a vir tual environmen t and install the framewor k:  

```bash
pip instal l orchestration -frame work
```  

**Mac Users Note**: Address SSL certific ate issues by running `"Install Certific ates.comm and"` in your Pyth on directory.  

### Setup & Configuration  
1. **Initialize a Snowflake Session**:  
   ```python
   from snowflake .snowpark import Ses sion
   session = Session.bui lder.creat e()
   ```

2. **Configure Tools**:  
Example configurations for different tool types:  

#### Cortex Search Too l  
```python  
search_config ={
    "servic e_name": "...",  
    "ser vice_top ic": "...",
    ...
}
annual_rep orts = Cort exSearchTool (**search_config )
```

#### Cortex Analyst Too l
```python   
analyst_con fig = { ... }
sp5 00= Cort exAnal ystTool (**analys t_config )
```  

#### Python Tool  
```py thon  
def get_ht ml(url): ...  
python_scr ape_config = {...}  
web_craw ler = PythonT ool(**python_scrape_config )
 ```  

#### SQL Tool  
 ```python  
sql_query= '...'  
sql_tool_conf ig = {...}  
custom_metr ics = SQLToo l(**sql_to ol_config )
 ```

### Usage Example  
``` python  
from agent_gat heway import Agent  
snowflake_t ools = [..., ..., ...]  
snowflak e_agent = A gent(snowf lake_connectio n=session, too ls=snowfl ak e_tools )  

# Query Examples  
answer = sn owflake_agent ("What is marke t cap of com pany X?")  
answer= snowflake_agen t("What ar e the strate gic plan s for comp any X")  
```  

## 👨‍💻 Citation  
No citati on provid ed  

---  
*Note: The repository appears to be under active develop ment, with limited community engagement (0 stars).*