<!-- Original Repository Metadata
Repository: RecoVerse
URL: https://github.com/Ol1ver0413/RecoVerse
Stars: 9
Language: Python
Description: A Multi-Agent Recommendation System
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning, Hybrid
Summarized on: 2025-08-01 22:16:39
-->

# Recoverse 🌟 — A Modular Multi-Agent Recommender System (1 ⭐)  

## �ink Repository Link  
https:// github.com/Oli ver04 1 3 /Reco verse  

## 🎯 Category  
**PrimaryCategory: Multi Agent**  
- Multi agent systems withmultiple AI entitiesworkingtogether  
- ** Evidence:** Foundkeywords:multi agent,collaborativeagents  
- Additionalrelevantcategories:Planning&Reasoning,Hybrid  

## ❓ Description  
Recoverse isanintelligent,modular,andex tensiblemulti agentrecommendationsystembuilt onthe Camelframework. ItintegratescollaborativeagentswithOceanBase’shybridtransactionalandvector databas ecapabilities todeliverpersonalized,explainable,andadaptive recommendationsacrossdiverse domains. Theproject includesa workflow diagram showingmulti agent collaboration,example outputs, andaworkflow image illustratinghow agents interact togenerate recommendations.  

## 💡 Paper Source  
No paper sourcementioned  

## ⛑️ Method/ Approach  
ReccoVerse employs a **multi-agent architecture** where eachagent isresponsiblefor aspecificcognitive task,such asunderstandinguserintent,reasoningoverhistoricaldata, andgeneratingtailored suggestions. The system supports **hybrid recommendations**, combiningcollaborativemethods,content-basedapproaches, andrule-augment edheuristics. It also provides **explanability** throughreasoningtraces fromeachagent. Thearchitecture leverages **OceanBas e’s hybrid transactionaland vector database** capabilities, alongwithembedding models likeSentenceTransformerEncoder forcontent representation.  

Key components include:  
- Decentraliz edagents handlinguser modeling,contentanalysis,filtering,ranking, andexplanation  
- Intent-aware mechanisms inferringbothexplicitand implicituserneeds  
- Pluggable workflows allowingcustomization fordifferentdomains  
- Integration withexternal databases andembeddingmodels  

## ✅ How toUse  
### 📁 Installation  
1. Clonerepository:  
   ```bash  
   git clone https: //github.com /Oliver04 /Re coVerse .git  
   cd RecoVerse  
   ```
2. Installdependencies:  
    ```bash   
    pip install - r requirements.txt  
    ```

### 🛠️ Configuration  
1.Import datasetsinto thedatabaseusing:  
     - `recover se/database/sqldb_store .py`  
     `- recoverse/datab ase/vectord b_store.py`

2.Configure database andembeddingmodel in `main.py`:  
  ```python  
   db_config = {  
       'host':'12 7. 0. 1',  
       ‘port’: 2 88 1,  
       ’user’:'lyz',  
        'password':'1 23 qwe',  
         'database':'Yelp'  
   }  

   from recosyste m.embedding import S entenceTransformerEncoder  
   embed_model = Sentenc eTransformerEncoder( model_name="/ home/ly z/Rag/m odel s/bge -m3")  
   ```

3.Run the system:  
```bash  
python main .py  
```

4.Testsingle recommendation viainteractive script:  
  ```python  
  from rec osystem.c ore import UserBusines sRecomm ender  
  fro m recosys tem.demo import ex amples_demo  

  recommender = Us erBusinessRecomme nder(  
      db_config= db_config,  
      api_key=' ',  #Optional  
      embed_model=e mb_model  
  )  

  i = 1  
  result = recom mender.re commend(username=examp les_demo[i ][1], qu ery=examples_d emo[i][ 0])  
  print("[ 推荐结果 ]：")  
  pr int(result)  
  ```

## 📘 Citation  
No citationprovided