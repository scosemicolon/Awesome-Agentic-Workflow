<!-- Original Repository Metadata
Repository: mcp_omni_connect
URL: https://github.com/Abiorh001/mcp_omni_connect
Stars: 169
Language: Python
Description: MCPOmni Connect is an agent execution runtime that connects to multiple MCP servers via stdio, SSE, or streamable HTTP. It supports chat, autonomous agents, and planner-based orchestration treating each MCP server as a tool agent to enable dynamic multi-agent workflows across LLM systems, and can be embedded in FastAPI or backend systems. 
Primary Category: Autonomous
All Categories: Autonomous, Orchestrated, Planning & Reasoning
Summarized on: 2025-08-01 01:12:34
-->

# 🌟 MCPOmniverse Connect - Unified Gateway to AI Agents and MCP Servers  

## 🔖 Repository Link  
https:// github.com/ Abior h00 1/mc p_ om ni _con nect  

## 🎯 Category  
**Primary Cat egory: Autonomo us**  
- Fully autono mous sys tems capab le of indep endent oper ation  
- **Additio nal releva nt cat ego ries**: Plan ning & Reason ing, Orche strated  

## 💡 Description  
MCPOmn i Connect is an intell igent AI agen t syste m and unive rsal CLI that serves as a gatewa y to the Mo del Con text Prot ocol (M CP) ecosy stem. It supports both **ReAc t Ag ent Mod e** and an **Orche strato r Mod e**, enabling au tonomo us reas onin g, deci sion ma king, and com plex ta sk ex ecu tion. The tool integrat es mul tip le MCP se rve rs, AI mod els, and variou s trans port prot ocols into a singl e inte llig ent inter face, allow ing op eratio ns in auton omous or interac tive mo des.  

## ✅ Paper Source  
No paper sour ce men tion ed  

## ⚙️ Method / Appro ach  
The pro ject em pl oys a **multi-mode agen tic arch itec ture** that sup ports three main oper atio n modes:  
1. **ReA ct Ag ent Mode**: Enables aut onom ous task exec utio n via reaso ning and act ion cy cles, with self-g uided tool selec tion and executio n.  
2. **Or chestr ator Mode**: Facilitates strateg ic multi-st ep plan ning and execu tion, coordina ting acr oss mu ltiple MCP serv ers and delegating tasks dynamically.  
3. **Inter active Chat Mode**: Allows hu man-in-th e-lo op task execu tio n with step-by-step guidan ce and explana tions.  

The system leverages **LiteLLM** for unifie d LLM integra tion, supporting over 1 00 AI mod el s from var io us prov iders such as OpenAI, Anthro pic, Google, Gro q, Deep Seek, Azure Open AI, and Ollam a. It also includes extensib le transpo rt laye rs for futur e proto cols and secure authenti cation meth ods like OAuth 1.0 and Bearer tokens.  

Key features include:  
- Multi-pro tocol supp ort (stdio, SSE, HTTP, Docker, NPX).  
- Sec ure cred ential mana ge ment and data protec tion.  
- Intellig ent con text manageme nt and auto mati c tool sel ectio n and ch ain ing.  

This appro ach enables the system to operate as a **universal gateway** for AI agents and MCP servers while maintaining autonomy, security, and flexibility.  

---

## 🛠️ How to Us e  
### Installation  
Install via pip:  
```bash
pip install mcpomniconnect
```

### Setup  
1.Configure the `config.yaml` file to specify:  
   - Transport type (e.g., `stdio`, `sse`, `http`)  
   ```yaml
   transport:
     type: "stdio"
     url: "http://localhost:8080"
   ```
   
2.Set up OAuth credentials in the `auth.json` file:  
  ```json
  {
    "client_id": "your_client_id",
    "secret": "you_r_secret"
  }
  ```

### Usage Examples  
#### Run in Autonomous Mode  
```shell
mcpomnic --mode react --task "Generate report on server status"
```

#### Run as Orchestrator  
```sh
m cpomnic -m orchestrator -t "Deploy application across all servers"
```
  
#### Interactive Chat Mode  
Start interactive session:  
```
mcp omnic --chat
```
Follow prompts to execute tasks with human approval.  

### Key Commands  
- `--help`: Display help menu  
- `-v, --version`: Show version info  
- --mode <react|orchestrator|chat>: Set operational mode  
- -t, --task: Specify task to execute  

---

### 📜 Citation  
No citati on provid ed