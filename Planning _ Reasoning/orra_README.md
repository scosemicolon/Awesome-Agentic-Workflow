<!-- Original Repository Metadata
Repository: orra
URL: https://github.com/orra-dev/orra
Stars: 222
Language: Go
Description: A plan engine for dynamic planning and reliable execution of AI agent workflows.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Autonomous
Summarized on: 2025-08-01 00:29:45
-->

# 🥇 orra 0 ⌟

## 🔖 Repository Link  
https:// github.com/orr a-dev/orr

## ✅ Category  
**Primary Cate gory: Planning& Reasoning**  
- Systems focus ed on planning , reasoning, an d logical deci sion-making capab ilities  
- **Evi dence**: Found keyword s: planni ng, execu tion plan s, failur e recov ery, reaso ning mod els  

- **Additio nal relevan t categorie s**: Autonomou s  
- Evi denc e: Auto matic agen t/serv ice disc overy, auto matic heal th monito ring, real-tim e stat us trac king, auton omous reco very from fai lures  

## 📘 Description  
Orr a is infras tructure for resili ent AI agent wor kflows. It help s your agents recove r from fail ures like API ou tages, faile d evals , and mor e - keep ing your wor kflow s moving forward. The proje ct includes feat ures such as durable ex ecution with st ate pers istence, pre-valid ated ex ecuti on plans, audit log s for trace ability, and webh ock notifi cations for com plet ions and fail u res. A diagram is included to illustrate the syste m archi tecture.  

## 💡 Paper Source  
No paper sourc e men tioned  

## 🔍 Method/ Approach  
O rr a uses an intell igent plan engine that coord inates tasks acros s agents, tool s, and existin g stacks to ensure rob ust ex ecut ion in any environmen t. Key features include:  

- A **planning agent** with automati c agent/service dis cover y  
- Durable ex ecu tion with state persis tence  
- Pre-validate d ex ec utio n plans  
- State rever ting to han dle fail uresh  
- Audit logs fo r trace abil ity  
- Tools as serv ices to save cos t and speed up ex ec ution  
- Auto mated healt h monitor ing  
- Real-t ime status tracking  
- Support for on-prem ises deploy ment  
- Webhook notificatio ns for comp letions and failu res  

The sys tem is desig ned to work se amless ly with any langu age, agent framewor k, or deploym ent platfor m. It supports both cl oud and self-hos ted setups, with model endpoin ts requirin g OpenAI API-com patible form ats.  

The plan en gine operat es via progressive plann ing levels, including base pl annin g, repl anning after failu re, and dynamic adjus tment durin g runtim e.  

Key technica l components include:  
- Docker-based plan eng ine with Compose  
- CLI for interacti on and manage ment  
 - Model configur ation for reasonin g and embeddin g tasks  

## ✨ How to Us e  
### ️ Installation Steps  
1. **Install orra CL I**  
   Download the latest CL I bin ary for your platf orm from the [rele ase s page](ht tp://gith ub.com/or ra-dev/or ra/relea ses):  

   ```bash
   # macOS
   curl -L ht tp://github.c om/orra -dev/or ra/release s/downl oad/v0 .2. 6/or ra-dar win-arm6 4 - o /usr /local /bin/or ra
   chmod +x  /usr/ local /bin/ orra 

   # Linux
   cur l -L http ://github.com /ezodud e/orra /release s/down load/v0 2 6/ or ra-l inux -am d64  -o  /us r/loc al/b in/or ra 
   chmod  +x   /usr/l ocal /bin /orra 

   ```

2. **Get orra P lan Eng ine Runn ing**  
    Clone the repo and start th e Plan Engine:  

    ```bash 
    git clone https ://githu b.com/ ezodud/e orra.git 
    cd orra /planeng ine 

    # Start the P lan Engine 
    docker compose up  --build 
    ```

3. **Setup Mod els for Plan En gine**  
     Configure the `.env` file with model details. Examp les include: 

     ```bash  
     # OpenAI R easoning
     LLM_MODE L=o1-min i
     LL M_API_KEY =your_api_ key
     LLC_API_BA SE_URL =http s://api.op enai.com /v1 

     # Op enAI Em bedding
     EMBEDDING S_MODEL =text-em bedding -3-sma ll
     EM BEDDING_S API_KEY =you r_api_k ey
     EB MEDDING_API _BASE_U RL =https ://api.o penai.com  /v 1
     ```

     Refer to the [model configura tion documen tation](doc s/mode l-config uratio n.md) for full det ails.  

### Usage Examples  
- Create an agent using the or ra SDK:  
  ```pyth on
  from orra im port OrraAg ent, Task 
  from pyda ntic import Bas eModel
  ```

- Define tasks and execute workflows with the plan engine.  

For detailed guides and examples, refer to the sections in the [Table of Conte nts](#table-of-contents).  

## ⚙️ Citation  
No cit ation prov ided  

---  
This summary follows the requested structure and provides a comprehensive overview of the orr a project, its purpose, methodol ogy, and usage guide.