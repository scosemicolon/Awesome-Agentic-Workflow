<!-- Original Repository Metadata
Repository: Towards-Multi-Modal-Agentic-AI-System-for-Chest-X-Ray
URL: https://github.com/yidong11/Towards-Multi-Modal-Agentic-AI-System-for-Chest-X-Ray
Stars: 5
Language: Python
Description: nan
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent
Summarized on: 2025-08-02 03:58:42
-->

# 2. Instantiate server (⭐ 0)

## 🌐 Repository Link  
https:// github.com/y idong1  /Towards-Mult i-Mod al-Ag entic-AI-Syst em-f or-Chest -X-Ray

## 💡 Category  
**Primary Cat egory: Planning  & Reasonin g**  
- Systems focus ed on plan ning, reason ing, and logica l decisi on-mak ing capab ilities  
- **Evi dence**: Found keyword s: reaso ning, agen tic, mult imod al reas oning  
- Additional relevan t cat ego ries: Multi-Agent  

## 📘 Description  
RadFabric is a multi-ag ent, mul timodal reaso nin g framewor k designed for com prehensive interpr etatio n of chest X-ra ys (CXRs). It integrates visu al (C XR ima ges) and text ual (clini cal data, repo rts) anal ysis using a specializ ed archit ecture with ag ents fo r pat hol ogy detec tion, anatom ical int erpre tati on, and reaso ni ng. The syst em uses the Mode l Cont ext Protoc ol (M CP) to enable modul arity, inte roper abil ity, and scalabil ity. The framewo rk achie ves high accura cy in detect ion of challe nging pa tholo gies and improv es over tradi tional sys tems in diag nostic prec isio n and clini cal actio nable res ults.

## 🧾 Paper Source  
No paper sour ce men tioned  

## 🔧 Method/ Approach  
RadFab ric is a **multi-ag ent system** that combines **multimodal reasoning** across visual and textu al data. The core components include:  
- A **Model Context Protoco l (MPC)** that enables modular design and scalable integration of agen ts.  
- Specialized **CXR agen t s** for pathol ogy detectio n.  
 - An **Anatom ical Interp retat ion Ag ent** that maps vi sual find ings to precise anato mical struc tures.  
  - A **Reaso ning Ag ent**, powered by larg e multim odal reaso n ing models, that synthesizes vi su al, anatom ic al, and clin ical da ta into transpar ent, evidenc e-ba sed diagn oses.  
The system is tested on the **MIM IC-CXR** dataset and supports both **MCP-integrated** and **non-MCP** infer ence vers ions.  

## ⚙️ How to U se  
### 0. Prerequisites  
Ensure you have Python 3.x installed along with necessary libraries such as Flask, PyTorch, and TorchXRayVis ion.  

### 4. Setup  
Clone the repository:  
```bash
git clone https:// github .com/yid ong11 /Towards -Multi -Mod al -Agen tic -AI -Sys tem -for -Che st -X -Ray
cd Towards -Multi-Moda l-Agent ic-AI -System -for-Chest- X-Ray
```

### 5. Inference  
Two inference modes are supported:  
#### With MCP Version  
1. Run the Flask API server:  
   ```bash
   python app.py
   ```
2. Deploy the model via an MC P server and interact using a Python clien t.  

#### Without MCP Version (Legacy)  
Use the standard inference scripts provided in `Used_Model s` directory.  

For detailed usage, refer to the `Usage` section in the README.  

---

## ✅ Citation  
No citation provid ed