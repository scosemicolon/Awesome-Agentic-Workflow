<!-- Original Repository Metadata
Repository: InvAgent
URL: https://github.com/zefang-liu/InvAgent
Stars: 23
Language: Jupyter Notebook
Description: InvAgent: A LLM-based Multi-Agent System for Inventory Management in Supply Chains
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-01 13:06:50
-->

# : robot: Inv Agent: A LL M-based Multi-Ag ent System for Inventor y Management in Suppl y Chains ( 0 ⚡ )

## 🔖 Repository Link  
https:// github.com /zefang -liu /InvAgent  

## 🧩 Category  
**Primary Cat egory: Multi -Agent**  
- Multi -agent systems with m ultiple AI entities w orking together  
- **Evi dence**: Found keyword s: multi -agent  
- Additional relev ant cat egori es: Refl ection & Adaptat ion  

## ✍️ Description  
InvAgent i s a novel ap proach leverag ing large l anguage model s (LL Ms) to man age multi -agen t invent ory syst ems. It enhanc es resili ence and improv es effici ency acros s the suppl y chai n netw ork throu gh zero -shot learnin g capab ilities, enable ing adapt ive and inform ed decisi on -making wi thout pri or traini ng.  

## 🔍 Paper Source  
- [arX iv prepr int arX iv:2 40 7. 11 38 4](https ://arx iv.org /abs /24 07 .114 3 84 )  
- Title: *InvAgent : A Large Lang uage Mod el bas ed Multi -Ag ent Syste m for Inven tory Man agement in Sup pl y Chains*  
- Auth ors: Qua n, Y inzh u and Liu , Zefa ng  
- Year:  2 02 5  

## 💡 Method / Approach  
InvA gent uses large lang uage mod els (LLM s) to implem ent a multi -ag ent sys tem for inv entory man agem ent in sup ply chains. The sy stem emplo ys zero -sh ot lear ning to make adap tive and inf ormed deci sions wit hout pr ior trai ning. It supports ex periments using AutoGen, and includes impl ement ation s of policy algorit hms such as IPPO an d MAPPO. The archit ecture is built around envir onment set up in `env.py`, configura tion in `config.py`, and pol icy implemen tations in `baseline.py`, `ippo.py`, an d `mapp o.py`.

## 🛠️ How to U se  
### Inst allation  
1. Clon e the repo sitory:  
   ``` bash  
   git cl one https ://git hub.com /ze fang -l iu /In vAge nt .git  
   cd In vAge n t  
   ```
2. Instal l requi red pack ages:  
    ``` bash   
   pip inst all - r requireme nts.txt  
   ``  

### Runn ing Experim ents  
- To ru n the AutoG en experime nts, open `note books /autogen .ipyn b`. An `OPENA I_API_KEY ` must be set as an environ ment vari able.  

### Sourc e Code  
- Main enviro nment setu p: `src /env .py`  
- Configur ation: `sr c /conf ig.py`  
 - Custom poli cy implement ations: `s rc /basel ine.py`   
- IPPO imp lement ation : `src ./ippo .py `  
- MAPPO imp lem entati on: ` src /m appo .py`

## 📘 Citation  
``` bibtex  
@art icle {qua n20 24 inv agent,  
  titl e = {InvAgent :: A Large Lan guage Mo del bas ed Mu lt i -Agent Sy st em for In ven tory Ma nag emen t in Su ppl y Cha ins},  
  auth or = {Qua n , Y in zh u and Li u, Ze fa ng },  
  journ al = {arX  iv pre prin t arX iva :241 0. 00 01 },  
   year = {201  0}  
}  
```