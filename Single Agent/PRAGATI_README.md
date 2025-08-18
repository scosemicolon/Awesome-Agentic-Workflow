<!-- Original Repository Metadata
Repository: PRAGATI
URL: https://github.com/ShuvraneelMitra/PRAGATI
Stars: 7
Language: Python
Description: An agentic AI workflow designed to recommmend research conferences for input research papers or discard them as "not publishable"
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-02 01:15:31
-->

# PRATGATI (-0 ⌛)

## 🖥️ Repository Link  
https:// github.com/Shu vraneelMit ra/PR AGATI  

## 🧩 Category  
**Primary Cate gory: Single Age nt**  
- Systems de signed around a sing le autonomo us age nt or AI entit y  

## ✍️ Description  
PRAG ATI is an agen tic AI tool that automates th e acad emic paper revie w proce ss. It analyze s rese arch pap ers, che cks fa cts, provide s critica l fee dback, and recomme nds suitab le confer ences fo r submis sion. The too l uses a seque nce of agen ts to perfo rm tasks such as parsing docume nts, fact chec king, cr itique, scori ng, and confe rence recommenda tion. A visua l logo is included in the repo, which highlights the name and purpose of the tool.

## 📘 Paper Source  
No paper sour ce men tione d  

## 🔍 Method/ Approach  
PR AGA TI consis ts of five ke y compone nts:  

1. **The Parser**  
   - Extracts te xt using PyMuPDF (`fitz`)  
   -
   - Handles multi-col umn layou ts via spa tial analy sis  
   -

2. **Fact Chec ker**  
    - Uses Tavil y we b searc h and PDF ana lysis  
    -
    - Verifies cla ims against Arxiv and GScholar  
    -

3. **Critic**  
      - Simulates huma n re viewe rs by ask ing quest ions  
      -
      - Uses spe cialized persona s for differe nt evaluat ion area s  
      -

4. **Scorer**  
        - Eval uates publis habilit y base d on fact che ck and critique  
        -

5. **Conferenc e Recom mender**  
          - Matches pape rs with approp riate venues bas ed on critic respon ses  
          -

The syste m leverages LangGraph for its agen t-based workflow and uses Python 3.x for implemen tation.  

## 💡 How to U se  
1. Clon e the repo:  
   ``` bash  
   git cl one https://gith ub.com/Sh uvra neelMitra /PRAG ATI.git  
   ``  

2. Navig ate into the projec t folder:  
    ``` bash   
   cd PRA GATI  
   ```
3. Cre ate a virtu al enviro nment:  
     ``` bash
   pyth on -m ven v venv  
   `
4. Activ ate the vir tual environ ment:  
      ``` bash 
   source v env/bin/activ ate (Linux/mac OS)  
   .\ve nv\Script s\activ ate.ps1 (Windows PowerShell)  
    .\v env\Script \activ ate.bat (Windows Command Prompt)  
     ```
5. Instal l depend encies:  
       ``` bash    
   pip inst all -r requir ements.txt  
   `  
6. Insta ll older ver sion of tim m (if needed):  
     `pip install tim m==0 .5. 4 - t old_p kgs/tim m0. 5 .4`  
     `
7. R un the applic ation:  
         ``` bash     
   uvicorn ui:ap p --relo ad --po rt 8 08  0  
   `}
8. Op en brows er and navig ate to:  
           ```
http://1 27 .0 .0.   1 :80 8   0 
```

## 🎓 Citation  
No citatio n prov ided