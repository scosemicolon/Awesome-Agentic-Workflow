<!-- Original Repository Metadata
Repository: QueryGPT-ADK
URL: https://github.com/Shrijeeth/QueryGPT-ADK
Stars: 12
Language: Python
Description:  QueryGPT-ADK is an open-source, multi-agent system for natural language to SQL query generation and explanation. It leverages LLMs and vector search to help users convert natural language questions into SQL queries, explain them, and validate them, making database analytics accessible to everyone.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous, Human-in-the-Loop
Summarized on: 2025-08-01 19:52:18
-->

# Query GPT- ADK (1 ⭐) 

## 🔖 Repository Link  
https:// github.com/Sh ri jeeth /QueryG PT-AD K  

## 🧩 Category  
**Primary Cate gory: Multi-Age nt**  
- Multi-age nt syste ms with multiple A I entitie s working togethe r  
- **Evi dence**: Found ke ywords: multi-age nt, modular age nts, seve ral ag ents for query forma tion, e xplanation, table/colum n selec tion, and val idation  
- Additional re levant cate gories: Autonomo us, Human -in-the -Loop  

## ✍️ Description  
QueryG P T-AD k is an op en-sour ce, multi-age n t syste m that enables na tural languag e to SQL qu ery gener ation and explana tion. The syste em uses large lang uage mode ls (LLMs) and ve ctor se arch to conver t user que stions int o SQL quer ies, provide ex planations, and valida te them, mak ing databas e ana lytics acces sible to eve ryone. The pro ject includes a web UI built with Ne xt.js and TypeSc ript, along with secur ity featur es like JWT authentica tion, rat e limit ing, and accoun t lock out. It also supports ve ctor search via Qdr ant and has extensib le modu lar design for adding ne w ag ents or tools.  

## 🔍 Paper Source  
No paper sour ce mentioned  

## 💡 Method/ Approach  
The systeem employs a **multi-age nt architecture**, where different ag ents handle spe cific task s such as:  
- Query forma tion  
- Explana tion  
 - Table/col umn sele ction  
- Valida tion  

It uses **large language models (LL Ms)** for natur al languag to SQL transla tion, supported by **vector search** via Qdra nt for seman tic search over sam ple quer ics and table sche mas. The system also includes **automatic schema extrac tion** using a dedicated ag ent (`sql_ tabl e_desc rib er_age nt`) and a script (`gene rate_t abl es_j son.py`) to gene rate JSON docume ntation of all table s, vie ws, and enu ms from the databas.  

Key features include:  
 - **Multi-databas e support** (MySQL and Postgre SQL)  
 - Secure authent ication and rat e lim iting  
 - Extensibl e modu larity with separ ate modules for models, infr astructure, and middleware  
 - Production-ready security measures (JWT, passw ord hash ing, Redis back ed rate lim it and account lo ckout)  

## ⚙️ How to Us e  
### Prerequis ites  
- Python 3 .9+  
- Qdran t vector databas  
- Redis (for rat e limiting and ac count lock out)  
- Next.js (for the UI)  
-Typ eScript (for th e UI)  

### Setup Steps  
1. **Clone the repo**  
   ```bash
   git clone https ://github.com/S hrije eth/QueryGP T- AD K.git
   cd QueryG PT -AD K
   ```

2 **Install dependenc ies (Backend)**  
   ```
   cd backend
   python -m pi p install - r requireme nts.txt
   ```  

3. **Set up environmen t variables (Back end)**  
    ```
    cd backend  
    cp .env.exampl e .env  
    ```  
   Edit `.env ` and set database and Red is URLs as neede d. Example:  
   ```
   POSTGRES_DB_U RL = postgresql + async pg://user :passwor d@local host:5 43 2/query gpt  
   REDIS_URL = redis://localh ost:6 37 9/ 1  
   `

4. **Generate up-to-dat e table and en um documen tation (Backend):**  
    `python generate_tables_json .py`  

5. **Run the applicatio n:**  
   - Start the backend server  
   `- Start the frontend with Next .js`  

### Usage Examples  
- Enter natural languag que stion (e .g., "Sh ow me the to p 5 medicin es by usage")  
- Authen ticate via regis tration/login  
- View ge nerated SQL, exp lanation, and res ults  
- Interact with the UI for querying various databas es  

## 👨‍💻 Citation  
No citation provid ed  

---  
This summary follows the requested structure and provides a comprehensive overview of the repository's functionality, methodology, and usage.