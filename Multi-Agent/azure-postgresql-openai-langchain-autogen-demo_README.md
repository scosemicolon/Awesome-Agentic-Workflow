<!-- Original Repository Metadata
Repository: azure-postgresql-openai-langchain-autogen-demo
URL: https://github.com/Azure-Samples/azure-postgresql-openai-langchain-autogen-demo
Stars: 27
Language: Jupyter Notebook
Description: Multi-Agent AI System with LangChain, AutoGen, Azure OpenAI GPT-4, and Azure PostgreSQL
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 11:37:31
-->

# **Azure Postgres + AutoGen + OpenAI Demo** (⭐ 0)

## 📘 Repository Link  
https:// github.com/Azur e-Samples /azure-postgrsql-openai-l angchain-autog en-demo  

## 🎯 Category  
**Primary Cate gory: Multi-Ag ent**  
- Multi-ag ent systems with m ultiple AI entities w orking together  
- **Evi dence**: Found k eywords: multi-ag ent, AutoG en, LangCh ain, ag ents collaborat ing, chat and act on data  

## ✍️ Description  
This repository demon strates a **mul ti-agent AI sys tem** built us ing **LangCh ain**, **AutoG en**, **Azure Op enAI G PT-4**, and **Azure Pos tgreSQL**. The system enables users to interact with a database via natural langu age, allowing agents to not only read data but als o perform actions like creating shipments, managing cust omers, and generating SQL quer ies. A Gradio UI provides a user-fri endly inter face for interaction. The archit ecture includes several ag ents such as SchemaAg ent, ShipmentAg ent and CRMA gent, all coordinated by AutoGen.  

## 🔍 Paper Source  
No paper sour ce mentioned  

## 💡 Method/ Approach  
The system uses a combination of **Lang Chain** for translating natural language into SQL, **Auto Gen** for orchestrating mul ti-agent workflows, and **OpenAI G P T-4 (Azure)** for generating SQL queries from natural language inputs. The **Azure Po stgreSQL** serves as the datab ase backend for storing shipment, custo mer, and produ ct data. Key components include:  
- A **Gr adio UI** for user interaction.  
- Multiple **agents** (SchemaAgent, Sh ipmentAgent, CRMAgent) that perform specif ic tasks.  
 - **Stored procedures** (e.g., send_shipment, add_customer) allow agents to modify database records.  
The overall architecture supports a **chat-and-act paradigm**, enabling users to both query and manipulate data through natural language.  

### 🧩 Architecture Overview  
The diagram shows a high-level view of the system, including the integration of various tools and services. The agents communicate and coordinate through AutoGen to achieve complex tasks.  

---

## 🛠️ How to U se  
### 1️⃣ Prerequisites  
- Python ≥ 3 .9 and < 3 .
- Azure account wit h:  
  - Azure Open AI Service (G PT- 4 deployed)  
  -- Azure Database for Postgre SQL (with required tables)  
- Libraries: `python-d otenv`, `psycopg 2`, and others listed in `requirements.txt`.  

### 2️₣ Setup Steps  
#### Clone the Repo  
```bash  
git clone git@github.com:Azure-Sam ples/azure-pos tgresql-op enai-langch ain-autogen-dem o.git  
cd azure-pos tgresq l-openai-la ngchain-aut og en-demo  
```  

#### Create Database Structures  
Use `SQL_Qu eries.sql` to set up the database schema and stored procedures.  

#### Configure `.env` File  
Create a `.env ` file with the following contents:  
```ini  
# Azure Op en AI  
AZURE_OP ENAI_KEY = your_openai_ap i_key  
AZUR E_OPENAI_ENDPOINT = https://your-o penai-endpoin t  
AZU RE_OPENAI_DPLO YMENT = gpt-  0  

# PostgreSQL  
POSTGRES_US ER = your_us ername  
POSTGR ES_PASSWORD = your_passw ord  
POSTGRE S_HOST = your_pos tgresql_host  
POSTG RES_PORT = 54 32  
POSTGES DB = your_databas e_name  
```  
For Google Colab, use:  
 ```python  
 from google.co lab import files  
 files.up load()  // Upload your.env file  
``` 

#### Install Dependencies  
``` bash  
python3 - m venv ..venv  
source ..ven v/bin/activ ate (Mac/Linux)  
.\..venv\S cripts\activ ate  (Windows)  
pip install - r requiremen ts.txt  
```   

### 3️⃝ Usage Examples  
- Ask: *"Which products with nam es are currently trac king in transit?"*  
- Or: *"Is Alice Joh nson a Cust omer?"*  

---

### 📝 Example Questions  
- Can you list all active shipments?  
- Add a new customer named "John Doe".  
- Generate a report of products in stock.  

---  

## ⚙️ Citation  
No citation provid ed