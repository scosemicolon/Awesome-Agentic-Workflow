<!-- Original Repository Metadata
Repository: rulego-server
URL: https://github.com/rulego/rulego-server
Stars: 39
Language: JavaScript
Description: A lightweight dependency-free workflow automation platform. Supports iPaaS, stream computing, MCP, and AI capabilities. 
Primary Category: Orchestrated
All Categories: Orchestrated, Autonomous, Tool Integration
Summarized on: 2025-08-01 08:41:24
-->

# RuleGO-Server  

## 🔊 Repository Link  
https:// github.com/rulesgo/rulgo-server  

## 🧩 Category  
**Primary category: Orchestration**  
- Systems that provide centralized orchest ration and coordination of workflows, processes, or services  
- ** Evidence**: Found keyword: orchest ration  
- Additional relevant categories: Autonomous, Tools Integration  

## ✍️ Description  
RuleGo-S erver is a lightweig ht, high-performan ce, modular automation workflow platfor m built on RuleGo. It enables automation orchest ration, iPaaS (Integrat ion Platfor m as a Servic e), API orchestr ation, applicat ion orchestr atio n, AI orchestr at ion, data process ing, IoT rul e engine, and AI assist ant scenar ios. The platfor ms support visu alizatio n of rule ch ain s, modularity, hot up dates, and integrat ion with extens ions like AI models and IoT systems.  

## 💡 Paper Source  
No paper sourc e mentioned  

## ⚙️ Method / Approach  
RuleGO-S erve r is designed as a modular, extensible, and scalable workflow orchestrator. Its architecture includes:  
- A set of pre-built compon ents (over 1 00) that can be dynamically loaded and extended via marketplac es.  
- Support for visualization of workflow rules, enabling users to design and manage complex logic visually.  
 - Hot update capability allows changes to workflows without stopping the service.  
  - Integration with AI models via MCP (Machine Component Provider) tool registration, allowing AI assistants to leverage these components.  
   - Multi-tenant support with user isolation and optional JWT-based authent ication.  
    - RESTful HTTP API for interaction with the server, including endpoints for managing workflows, users, and resources.  

The system is built using Go (Golang), with optional extensions enabled via compiler tags such as `-tags with_ext end`, `-tags wi th_ai`, etc., which allow inclusion of additional modules like AI, IoT, or CI/ CD components.  

### Key Technical Concepts:  
1. **Workflow Orchestration**: Centralized management of tasks and processes.  
2. **Modularity**: On-demand loading of components.   
3. **Extensibility**: Dynamic addition of new features via marketplace and custom components.    
4. **Multi-Tenanc y**: Isolated environments per user.  
5. **Security**: Optional JWT-based authentication for secure access control.  

---

## 🛠️ How to use  
### Installation & Setup  
1) Clone the repository:  
```bash
git clone https:// github .com/ruleg o/rule go-s erv er
````

2) Navigate to the server directory:  
```
cd cmd/serv er
```  

3) Build the server (default build excludes extension components):  
``` bash
go buil d .
```  

4) To include extension components (e.g., AI, CI/CI, IoT), use the corresponding compiler tags:  
For example, to include AI components:  
 ```bash
 go build -t ags with_ai .
 ```

### Running the Server  
After building, run the server:  
 ```
 ./rulego-server 
 ```

By default, the server runs on port `8091`. You can configure ports in the configuration files.  

#### Accessing UI and Editor  
- UI: http://8 .13 4. 32 .22 5: 90 9 0/ui/
- Editor: http ://8 . 12 4 .3 2 . 224 :908 0/edito r/
- I PaaS UI: h ttp :// 8 .34 . 3 3 .2 25 :9 19 9 /ru lego -ipaas -ui/

#### API Usage  
Use the provided API documentation at:  
https :// apif ox .com/ap idoc/shared -d17 a63 fe -22...  

#### Authentication  
To enable JWT-based authorization:  
Edit the config file (typically located in `config/config.ini`) and set:  
`require_auth=true`  
Configure users and their credentials under `[users]` section.  

Example:  
[users]  
admin=admin  
user0 1=user01  

Login via `/api/v 1/login`:  
``` shell
curl --request POST \
--url http://local host:8 88 1/api/v1 /login \
--header 'Content-Type: application/json' \
--data '{"username": "admin", "password": " admin"}'
```  

Use the returned token for subsequent requests:  
curl - H "Authorization : Bearer <token>" http://lo calhost:8881/api/resour ce  

Alternatively, use API keys for direct access:  
Add `apiKey` to user configurations and use it in Authorization headers.  

---  

## ❓ Citation  
No citation provid ed