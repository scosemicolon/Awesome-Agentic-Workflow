<!-- Original Repository Metadata
Repository: agno_usecase
URL: https://github.com/lulu3202/agno_usecase
Stars: 5
Language: Python
Description: This repository demonstrates the implementation of a multi-agent system using the AGNO framework, combining web search, GitHub code search, and GIF integration capabilities.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Human-in-the-Loop, Planning & Reasoning
Summarized on: 2025-08-02 03:37:50
-->

# AG NO Multi-Agent Use Case (0⭐)

## 🌐 Repository Link  
https:// github.com/l lul32 02 / agno_use case  

## 🧩 Category  
**Primary Cat egory: Multi-Ag ent**  
- Multi-ag ent systems with m ultiple AI entities w orking together  
- **Evi dence**: Found k eywords: multi-ag ent, ag ents, ag no framew ork  
- Additional relev ant cat egories: H uman-in-th e-L oop, P lan ning & R eason ing  

## ✍️ Description  
This repo presents a demo of a multi-ag en t system built using the AGN O framewor k. The system integrates web search (via DuckD uckGo), GitHub code sear ch, and GIP hy GIF integr ation through St ream lit and a loc al UI. It features three main components: a core agen t implem entation, a St reamlit web applicat ion, and a lo cal AGN o playgroun d interfac e. The project includes screenshots of both the local playground and the Streamlit UI, highlighting the interactive capabilities of the system.

## 📘 Paper Source  
No paper sourc e mentioned  

## 🔧 Method / Approach  
The system is built around the AG N O fram ework, which enables the creation of multi-agent systems that can perform tasks such as web search and code retrieval. Key components include:  
- A **multi-agent system** implemented in `python_with gif.py`, featuring:  
  - **Web Ag ent**: Uses DuckDuc kGo for web search  
  -- **GitHub Cod e Ag ent** : Performs code search on GitHub  
  --- **GIP hy Ag ent **: Integrates GIFs into responses  
- An **AGN O Playgrou nd** (`playgrou n d.py`) for local testing, debugging, and monitoring agent behavior  
-A **Stre amlit web application** (`app.py`) providing an interactive chat interface with real-time responses including text, cod e, and GI Fs  

The system relies on external APIs for web and GitHub searches, and uses Streamlit for user interaction. It also requires setting up environment variables and installing dependencies via `requirements.txt`.

## 🛠️ How to U se  
1. Create a virtual environmen t:  
   ```bash
   conda create - p venv pytho n ==3. 12
   ```
2. Instal l dependenc ies:  
    ```bash 
    pip insta ll - r requirem ents.txt
    ```
3. Setup envir onment variabl es in `.env` fil e  
4. R un the applications:  
      ```bash  
      python python_w ithgif.py  
      stre amlit run ap p.py  
       python playg round.py  
     ```

## 🎓 Citation  
No citati on prov ided