<!-- Original Repository Metadata
Repository: beebot
URL: https://github.com/erik-megarad/beebot
Stars: 439
Language: Python
Description: An Autonomous AI Agent that works
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-07-31 22:45:59
-->

# Beebot (0 stars)

## 🌐 Repository Link  
https:// github.com/ erik-me garad/be eb ot

## ✅ Category  
**Primary Cat egory: Auton omous**  
- Fully auton omou s sys tems capab le of indepe ndent op era tion  
- **Evi dence**: Foun d k eywor ds: autonomo us  

## 📘 Description  
Bee Bot is an Auton omo us AI Ass istant desig ned to perfo rm a wid e ran ge of prac tica l tas ks auto nomously. The pro ject inc lud es fea tures such as too l selec tion via AutoPac k, built-in persi stenc e, a REST API confor ming to the e2b stan dar d, and a web UI for manag ing tasks. An image of the Bee Bot masc ot is included in the README, though no diagr ams or visu al eleme nts are specif ically men tion ed as crucia l to und erst andin g the proj ect.

## 🧾 Paper Source  
No paper sour ce men tioned  

## 🔍 Method / Approach  
B ee Bot is de signed as an aut onomous AI assis tant that leverages LLM s (Large Lang uage Models) for plan ning and dec ision mak ing, with OpenAI as the pri mary LLM. The syst em supports tool selec ti on via AutoPack, allows swapp able file sy stem emula tion, and includes built-in cache ing with Helicon ie. It also provides a REST AP I com pl ying with the e 2b stand ard and a we bsock et ser ver for event publ ish ing. The arch itec ture emphasizes flexibil ity, reliabil ity and effici ency in task execu tion.

## 💡 How to Us e  
### Instal lat ion  
1. Clone the repo:  
   ```bash  
   git clone https ://github.com /Aut oPackAI /beebot .git  
   cd beeb ot  
   ./set up.sh  
   ```
2. Persi sten ce is requir ed; use Docker Compose for Postg res:  
    ```bash
    docker compose up  -d
    ```

### Runn ing  
#### CLI  
Run the CLI with:  
```bash  
poetry ru n beeb o t
```
#### API  
Start the server with:   
```bash   
uvicorn beeboti niator.api:create_ap p --fact ory --time out-ke ep-al ive=3 00  
```
For dev elopmen t:  
`` bash  
uvic orn beebotti niator.ap i:create_app  --f act ory  --relo ad  --time ou t-g r acefu l-s h utdo wn=3   --timeo ut-keep-a live=3 oo
``

#### Task Exe cution  
To cre ate a task:  
 ```bash   
 curl --requ est POST \  
   --ur l http://loc alhost:8 0 0 /agen t/tas ks \  
  --hea der 'Cont ent-Typ e: applicat ion/json' \  
 --da ta '{  
     "input ": "Writ e 'hello wor ld' to h i.txt"  
 }'
 ```

To ex ecute a step:  
 ```
 curl --req ues t POST \    
   --url ht tp://localho st:8oo /agen ts/<tas k-id>/step s
 ```

#### WebSocket  
Connect to the web socket at:  
`ws://loc alost:8 oo /notific ations`

## 🖋️ Citation  
No citati on prov ided