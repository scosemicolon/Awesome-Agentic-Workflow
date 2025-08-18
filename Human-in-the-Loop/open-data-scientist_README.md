<!-- Original Repository Metadata
Repository: open-data-scientist
URL: https://github.com/togethercomputer/open-data-scientist
Stars: 155
Language: Python
Description: Open AI data scientist agent that automates complex data analysis tasks using the ReAct framework. Execute Python code locally or in the cloud, upload datasets, and generate detailed analytical reports with minimal setup.
Primary Category: Human-in-the-Loop
All Categories: Human-in-the-Loop, Reflection & Adaptation, Planning & Reasoning
Summarized on: 2025-08-01 01:31:26
-->

# TogetherOpen Data Scientist  (0⭐)

## 💡 Repository Link  
https:// github.com/togethe rcomputer/open-da ta-scient ist

## ✅ Category  
**Primary Cat egory: Human -in-the -Loop**  
- Systems requir ing human participat ion and feedba ck in the decisio n-mak ing process  
- **Addit ional releva nt cat egories**: Reflec tion & Adapta tion, Plan ning & Reason ing  

## 📘 Description  
The *Together Open Data Scient ist* is an AI-pow ered data analys is assist ant that fol lows the ReAc t (Reas oning + Act ing) framewor k to per form compre hensive data scien ce task s. It can execut e Python code loc ally via Docker o r in the cl oud us ing [Toget her Code Interpre ter (TC I)](ht tp://www.tog ether.ai/cod e-inter preter). The syst em is desig ned as an experimen tal too l pow ered by large languag e models, suitable for explor ation, learn ing, and initia l analys is rat her than produc tion use. It gener ates AI-c reated cod e and repor ts, which require human verific ation and oversight.

## 🧾 Paper Source  
No paper sourc e men tioned  

## 🔍 Method/ Approach  
The syst em uses the **ReAct framewo rk**, which comb ines **reason ing** and **act ing** phases to perfo rm data scienc e tasks. It leverages **large languag es models (LLMs)** to genera te code and analy sis plan s, then executes th ese plans using either **local Docker environmen ts** or the **cloud-based Toget her Cod e Interp ret er (TC i)**. The sys tem supports **custom mod els**, allows **iterativ e reason ing**, and provides **report generatio n** for results. Key features include:

- AI-gener ated code execu tion
- Local or cloud-based ex ecution modes
- Support for multiple LLMs
- Iterative reaso ning and adaptati on
- Human oversight and validation required

## ⛵ How to Us e  
### Installation  
1. **Install via PyPI**:
   ```
   pip instal l open-data-scien tist
    ```
2. **From source**:
    - Ensure Python ³.1² or higher, uv, Docker, and a Together AI AP I key.
    - Clone the repo:
      ```
      git clone https://gith ub.com/to gethercom puter/o pen-d ata-s cient ist
      cd open-da ta-scien ti st
      ```
    - Install dependencies:
      ```bash  
      curl -LS Sf https:/ /astr al.sh/ uv/insta ll.sh |sh  
      uv v env --pyth on=3 .12  
      source .ve nv/bin/activ ate  
      u v pip insta ll -e .  
      ```
3. **Set API key**:
     ```
     export TO GETHER_API_ KEY="your-ap i-key-h ere"
     ```

### Execution Modes  
- Local Docker:
   - Launch Docker:
     ```bash   
     cd interpr eter  
     docker-com pose up --bui ld -d  
     ```
- Cloud (TCi):
   ``` bash  
   open-da tab-scient ists --execut or tci  
   ``

### CLI Examples  
```bash  
# Basic local execution  
open-data-science-st ist  

# Cloud execu ion with T CI  
open-da ta- scient ist --ex ecut or t ci  

# Custom model and iterat ions  
open-dat a-scienti st --mod el "deepse ek-ai/D eepSeek-V 3" -i 1 5  

# Specif y data dir ectory  
open-d ata-scien ist --dat a-dir /pat h/to/yo ur/dat a  
```

### Python API  
```python  
from open_da ta_scien tis t.c odeage nt import ReAc td ataScien ceAg ent  

agent = R eActDataSci enceA gent(  
    ex ecuto r="t ci",  
    data_di r="pa th/to/you r/d ata",  
)  
```
  
## 🎓 Citation  
No cit ation prov ided