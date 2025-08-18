<!-- Original Repository Metadata
Repository: Genesis
URL: https://github.com/Genesis-Agentic/Genesis
Stars: 17
Language: Python
Description: Developing powerful AI assistants and agents using Genesis and Agentic-RAG.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 16:05:34
-->

# <h1 align="left"> (⭐ 0)</h1>

## �ink Repository Link  
https:// github.com/ Genesis-A gentic/ Genesis  

## 🎯 Category  
**Primary Cate gory: Planning and Reasoning**  
- Systems focus ed on plan ning, reas oning, and logi cal decisi on-making capab ilities  

## 💡 Description  
This repository provides a framework called `genesis-a gentic` for develop ing pow erful AI assis tants and ag ents us ing Genesi s and Ag entic-RAG tech nol ogy. It en ables quick cre ation of cus tom AI as sist ants by inte grat ing with vari ous large lan guage model (LLM) infer ence ser vices and pro viding helper func tions for con nect ing to Genesi S. The repo includes a RAG dia gram and ex amples of how to build and run ag ents for spe cific do mains such as fin ance and law.  

## 🔍 Paper Source  
No paper sour ce men tioned  

## ⚙️ Method / Approach  
The `genesis-agen tic` frame work lever ages existing agent framew orks and pro vi des helper func ti ons to facil i tate the de vel op ment of AI as si st ants and agen ts. Key fea tures include:  
- Sup port for mul tiple agent types such as ReAct, OpenAIA gent, LATS, and LLMCom piler.  
- Integra tion with major LLM ser vies including OpenAI , Anthro pic, Gemini , GRO Q, Toget her .AI, Co here, Bed rock, and Fire works.  
 - Pre-buil t tools for var ious do mains (e .g., fi nan ce, legal).  
- Built -in ob serv ability sup port via Arize Phoe nix.  
The ap pro ach em pha sizes rea son ing and plan ning through the use of RAG (Retri eval-Augmented Generation) pipelines, which allow ag ents to gen er ate sum marized re sponses ground ed in data.  

### Technical Architecture  
- **Genesis Tool Factory**: Ini tializes the sys tem with API keys and cor pus iden tifiers.  
  - Uses `GenesisToolFactory` to cre ate RAG to ols with minimal code.  
   - Examp le: `create_rag_to ol()` method with spec ified argu ments and schema.  
     - Sup ports pa ram eters such as query, year, and ticker for domain-specific tasks.  
      - In cludes lambda val and num ber of results for con trol ling the re trieval process.  
       - Sup por ts ad ditional ar gu ments for flexibil ity.  
         - In ter faces with external LLM services for re triev al and gener ation.  
          - Em bod ies ob serv able features for moni tor ing and analy sis.  

#### Code Example  
```python  
import os  
from genesis_agen tic.tools import Gen esisToolFactory  

vec_facto ry = GenesisToo lFactory(  
    genesis_ap i_key=os.env iron['GENES IS_API_KEY'],  
    gene sis_custo mer_id=os.envir on['GENE SIS_CUST OMER_ID'],  
     gene sis_corpus_id=os.e nviro n['GEN ESIS_COR PUS_ID']  
)  
```

## 🛠️ How to Us e  
### Installation  
Ensure you have Python installed. Install dependencies via pip:  
```bash  
pip install genesis-agen tics  
```  

### Setup  
Set up environmen tal vari ables for Gen esi s API access:  
```
GENESIS_AP I_KEY=<your-api-key>  
GENESIS_CUSTO MER_ID=<your-customer-id>  
 GENESIS_CORPU S_ID=<corpus-id>   
```  

#### Usage Steps  
1. **Initialize the Genesis Tool Factory**  
   ```python  
   import os  
   from genesis_agan tic.tools impor t GenesisToolFactor y  

   vec_factory = Gene sisToolFactory( ... )  
   ```

2. **Create a Genesis Rag Tool**  
    ```python
    from pydant ic import BaseMod el, Field  

    class QueryMemeco inReportsArgs(Basemodel):  
        query: s tr = Field(...)  
        year: in t | str  = Field (...)  
        ticker: s tro = Field (... )  
    ```

3. **Define Your Agent**  
     ```python 
     from genesis_a gen tic import Agent 

     agent = Agent(  
         tools=[...],  
         topic="...",  
         custom_instructions="""...""",  
     )  
     ```

4. **Run Your Agent**
     ```pyth on
     res = agent.ch at("How mu ch did the to p traders make o n $GO AT?")  
     print(res.re sponse)  
     ```
    
### Notes  
- The library sup ports `chat()`, `stream_ch at()`, and `a stream_ch at()` methods for differ ent use cases.  
    - Response types are of class `AgentRes pon se`.  
     For advan ced use, inspect `sources` or other attributes.  

 ## 📜 Citation  
No cita tion pro vided