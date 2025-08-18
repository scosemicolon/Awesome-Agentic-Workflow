<!-- Original Repository Metadata
Repository: CryptoAgents
URL: https://github.com/sserrano44/CryptoAgents
Stars: 14
Language: Python
Description: CryptoAgents is a sophisticated multi-agent LLM framework specifically designed for cryptocurrency trading. It leverages specialized AI agents working as a coordinated trading desk to analyze crypto markets, conduct research debates, execute trades, and manage risk in the 24/7 cryptocurrency ecosystem.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated, Human-in-the-Loop
Summarized on: 2025-08-01 18:14:42
-->

# Crypto Agents: Multi Agent LLM Crypto Trading Framework  (0 stars)

## 🖥️ Repository Link  
https:// github.com/ss errano4 4/Crypt oAgents  

## 🧩 Category  
**Primary Cat egory: Multi-Ag ent**  
- Multi-ag ent systems with m ultiple AI entities w orking together  
- **Evi dence**: Found keyword s: multi-ag ent, ag ents, team s, role-based sy stem  
- Additional relev ant cat egories: Orchestr ated, Human -in-the-Lo op  

## ✍️ Description  
CryptoAgents i s a multi-ag en t framewor k that uses LLMs to simulate a profe ssional tradi ng desk for crypt ocurrency trad ing. The sys tem includes speci alized ag ents for market anal ysis, resear ch debat es, risk manag ement, and port folio manageme nt. It supports real-tim e data from CoinMark etCap and provides a CLI for monit oring analy sis. The archi tecture is desig ned for cont inuous operati ons in the crypt o market.

## 📘 Paper Source  
No paper sourc e mentioned  

## 🔧 Method / Approach  
The framew ork employs a multi-agen t system where different ag ents perform spe cialized tasks in parall el and sequenti ally. These include:  
- Crypto Market, Socia l, News and Fundam entals Anal ysts  
- Bull vs. Bear Resear cher s with a Re search Manag er  
- Risk Anal yst s (Aggres sive, Neutra l, Conser vative)  
- A Portfol io Manag ers for final decisi on making  

The system integrates with CoinMark etcap for real-t ime data and uses L LM models for analy sis and strate gy. The design emphasizes orchest ration and human-in-the-loop intera ction through CLI and configura ble depth settings.

## 💡 How to Us e  
### Installation Steps  
1. **Clone the repo**:
``` bash
git cl one https://gith ub.com/sserra no44/ Cryp toAgents .git
cd Cryp t oAgents
```  
2. **Set up virt ual environm ent**:
 ``` bash
 conda creat e -n cry ptoagents pytho n=3 .13  
 conda activ ate cry p toagents
```   
3. **Install dependencie s**:
 ```
 pip inst all -r requir ements.txt
```  

4. **Setup API keys** (choose either option):  
**Option  1**: Env varia bles  
``` bash  
export OPENA I_API_KEY = your_ openai_api_k ey  
export COI NMARKE TCA P_API_KEY=y our_co inmarketcap_ap i_key
``` 

**Option   2**: `.env` file (recomm ended)  
```bash  
cp .en v.exam ple .env  
# Ed it .env an d add your APIs
```   

### Usage Example  
After setup, run the CLI to start the trading desk simulation:
``` 
python main.py
``` 
This will initiate the multi-ag ents and allow real-time monitoring via CLI.

## ⚙️ Citation  
No citatio n provided