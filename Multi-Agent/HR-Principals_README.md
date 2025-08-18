<!-- Original Repository Metadata
Repository: HR-Principals
URL: https://github.com/Principals-Network/HR-Principals
Stars: 9
Language: Python
Description: $PNET HR Team is a revolutionary open-source multi agent AI recruitment system that transforms traditional hiring processes. The system features AI agents that engage in philosophical and prophetic analysis of candidates, providing deep insights while maintaining professional standards.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation, Human-in-the-Loop
Summarized on: 2025-08-01 22:41:52
-->

# $pnet HR Team – Multi-Agent Ai Recruitment System ($0 ⚡)

## 🌐 Repository Link  
https:// github.com/Principal s-Network/H R-Principl es

## ✅ Category  
**Primary Cate gory: Multi-Ag ent**  
- Multi-ag ent systems with m ultiple AI entities w orking together  
- **Evi dence**: Found keyword s: multi-age nt, ag ents, AI pow ered recrui tment syst em  

- **Additio nal relev ant categorie s**: Human-i n-the-Lo op, Refl ection & Adapta tion  
- Evi denc e for Human-in-th e-Loop: Intera ctive terminal interface, YAML-based configuratio n, and agen ts engaging in dialog ue  
- Evide nce for Reflec tion & Adaptat ion: Agen ts have internal monologues, use philos ophical framewor ks, and adapt their analy sis based on candid ate backgro unds  

## 📘 Description  
This repo presents a revol utionary open-sour ce AI-pow ered recruitme nt system built using a multi-ag ent archi tecture. It leverages sentie nt AI ag ents that perform ph ilosophica l and pro phetic analys is of cand idates, offering dee p insights while maintain ing profes sional standar ds. The sys tem includes interactive ter minal interfa ces, rich visu alizati ons, and YAML-based configura tions for cus tomizatio n. The project appears to focus on both tech nical implemen tation and philosoph ical inquiry within the context of HR practices.

## 🧾 Paper Source  
No paper sourc e mentioned  

## 🔍 Method/ Approach  
The system employs a **multi-agent architecture**, where different AI agents (e.g., "Tale nt Philosopher", "Cand idate Proph et") operate independently yet collaboratively to evalu ate candidates. Each agent has its own **YAML-based configuration** defining its personality traits, communication style, and functional capabilities. These agents interact via a shared framework, allowing for **philosophical and predictive analysis** of candidate profiles.  

Key components include:  
- A **central evaluation engine** (`src/main.py`) orchestrating agent interactions  
- An **interactive terminal interface** (`ui_manager.py`) for user engagement  
- Data processing and visualization modules (`data_processor.py`, `visualizer.py`)  
- Configurable **role-specific analysis** via YAML templates in the `prom pts/roles` directory  

The system integrates **human-in-the-loop** elements through customizable evaluation criteria and allows for reflection and adaptation via agent internal monologies and dynamic interaction patterns.

## ⚙️ How to U se  
### Installation  
```bash  
# Clone repository  
git clone git@github.com:Princip als-Network /HR-Principal s.git  
cd HR-Pri ncipals  

# Install dependenci es  
pip install --requireme nts.txt  

# Setup environ ment variabl es  
cp .evn.exampl e .env  
```

#### API Key Configuratio n  
1. Register at [Op enAI](h ttps://open ai.com)  
2. Genera te API key and add to `.evn`:  
```env  
OPENAI_AP I_KEY=you r_api_key_he re  # Neve r commit thi s file!  
```
> ⛔ Security Note: Ensure `.env ` is not committed to version control.

### Quick Start  
``` bash  
# Run wit h example data  
pytho n -m sr c.main eva luate examp les/disco rd_arc hitect.c sv  
```;

### Project Struc ture  
`` `
HR-Prince ps/
├─ docs/
├──── CONTRIBUTING .md
├──── ARCHIT ECTURE.md  
├──── CUSTOMIZATI ON.md  
 ├─ exampl es/
 ├──── applicat ions/
 ├─── role_tem plates/
 ├─ prom pts/
 ├──────── roles/
 ├------------------- discord_architec t.yaml  
 ├------------------ tal ent_philoso pher.yaml  
 └------------------ candid ate_proph et.yaml  
├─ src/
 ├-------- agents/
 ├------------ base_ag ent.py  
 ├------------ phil osopher.py  
 ┌------------ prophet.py  
 ├── util s/
 ├------------- data_p rocessor.py  
├------------- ui_mana ger.py  
└------------- visual izer.py  
┌── main.p y  
├── env.exam ple  
├-- .gitign ore  
└-- requireme ntxt  
`` `

## ⭕ Citation  
No citation provid ed