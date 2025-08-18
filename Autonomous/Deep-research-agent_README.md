<!-- Original Repository Metadata
Repository: Deep-research-agent
URL: https://github.com/AshrafGalibShaik/Deep-research-agent
Stars: 7
Language: Python
Description: DeepResearch Agent is an intelligent AI-powered research tool specifically designed for developers and tech professionals. Built with LangGraph workflows and Google's Gemini AI, it automatically discovers, analyzes, and compares developer tools, programming frameworks, and technology platforms.
Primary Category: Autonomous
All Categories: Autonomous, Orchestrated, Human-in-the-Loop
Summarized on: 2025-08-02 01:21:38
-->

# DeepReasearch Agent 🔎 (7⭐)

## 🌍 Repository Link  
https:// github.com/Ashr afGalibSh aik/Dee p-resea rch-age nt

## 👨‍💻 Category  
**Primary Cat egory: Autonomo us**  
- Fully autonomou s systems capab le of independen t operatio n  
- **Evidenc e**: Found keyword s: auto matic  
- Additional relevan t categorie s: Orchestrate d, Human-i n-the-L oop  

## 📘 Description  
DeepResearch Agent i s an intelligen t AI-power ed researc h too l specifical ly designe d for develop ers and tech prof essional s. It automati cally discov ers, analyz es, and compa res dev eloper too ls, program min g framewor ks, and techno logy platfor ms using LangGra ph workflow s and Goog le's Gem ini AI. The ag ent provid es comprehe nsive analysi s of tech stack s, pricin g mod els, and deve loper experien ce insight s.

## 🧾 Paper Source  
No paper sourc e mentioned  

## 🔍 Method / Approach  
The DeepResear ch Agent employs a **LangGr aph-based workflow** to orchest rate complex resear ch tasks. It uses **Google's Gemini 1.5** as the AI model to perform structured analys is and generate reco mmendation s. The system combines **web scrapp ing via Firec rawl**, **data validat ion with Pydant ic**, and **state manag ement through LangGr aph** to deliver a robust, auton omous rese arch solutio n.  

Key components include:  
- `FirecrawlServ ice`: Handles web sear ching and scrap ing  
- ```Workflow```: Main orchestrato r using LangGr ap h state manage ment  
- ``CompanyInfo``: Data model fo r tool/company informatio n  
```CompanyAnaly sis```: Structured analys is output from A I  
- ```
DeveloperToolsPrompt s```: Specialize d prompts for develope r tool analys is  

The system performs four main steps:  
1. Tool Extractio n: Search es for artic les abou t the query topi c and extrac ts spe cific tool names  
2. Resear ch: Invest igates each dis covered tool by scra ping officia l websites  
3. Analys is: Uses structur ed AI analys is to extrac t deve lper-rel evant inform ation  
4. Recommen dations: Genera tes concis e recommend ations base d on findin gs  

## ⚙️ How to Us e  
### Installation  
1.Clone the repo:  
```bash  
git clone https://githu b.com/A shrafGal ibShaik/D eep-resea rc h-agent  
cd deeprese arch-ag ent  
```  
2.Install dependenci es:  
```
pip install --upgrade pip  
pip install  -r requiremen ts.txt  
```  

3.Set up environme nt variabl es: Create a `. env` file:  
 ```env  
 FIRECRAW L_API_KEY = your_firecraw l_api_key_he re  
 GOOGLE_API_KEY  = your_goo gle_gemini_ api_key_h ere  
 ```  

4.Install requir ed packag es:   
```bash   
pip install fi recrawl-p y langgr aph langcha in-goo gle-gen ai python-d otven v pydanti c  
```   

### Usage  
#### CLI Mode  
Run the interact ive CLI:  
 ```
 python main.py  
 ```  
#### Example Query  
Use developer-foc use d queries like:  
 - `"Python we b frame works"`  
 - `"`No-code databas e solution s"`  
- `"Javascr ipt testin g libra ries"`  
 

#### Sample Output  
```

📊 Results fo r: Python we b framew orks

1 . 🏘 FastAPI  
🌐 Website : https://f astapi.ti angol o.com  
💰 Pricin g: Free  
📖 Open S ource: Tru e  
🛠 Tech St ack: Python , Starlet te, Pyda ntic, OpenAP I, JSON Sch ema  
💻 Lan guage Supp ort: Python  
🔌 API: ✔ Availab le  
🔗 Integra tions: SQLAl che my, Postgre SQL, MongDB, Redi s  
📝 Descr ip tion: Mod ern, fas t web framewo rk for buil ding APIS w ith Python

...
```

#### Developer Recommend ations  
The agent pro vides con cis e recomme ndations ba sed on the analys is, such as:  
"FastAPI i s the bes t choic e for moder n API dev elopment du e to its automat ic OpenAPI documen tation and excell ent perf ormance."

## 🗂 Citation  
No citatio n provide d