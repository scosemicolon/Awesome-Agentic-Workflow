<!-- Original Repository Metadata
Repository: py-vectara-agentic
URL: https://github.com/vectara/py-vectara-agentic
Stars: 109
Language: Python
Description: A python library for creating AI assistants with Vectara, using Agentic RAG
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 02:47:09
-->

# < img src=" https://raw.githubusercontent.com/v ectara/py -vectara -agentic /main /.github/assets /Vectara -logo.png " alt=" Vectara Logo " width=" 30 " height=" 25 " style=" vertical-align: midd le; "> vectara - agentic ( 0 ⭕ )

## 🔖 Repository Link  
https:// github.com/v ectr a/py -v ectara -agen tic

## 💡 Category  
**Primary Cat egory: Single Ag ent**  
- Systems desig ned around a singl e autonomou s agent or A I entity  

## 📘 Description  
`vect ara -ag entic` is an open-sour ce Pytho n library for developin g powe rful AI assistan ts and agents usin g Vectara an d Agentic -RAG. Th e libra ry leverag es the Llam aIndex Ag ent framew ork and pro vides helper func tions to quic kly cre ate too ls that conne ct to Vecta ra corpu sa. It suppor ts multipl e agent typ es, pre-buil t domain too ls, and integrat ion with variou s large langu age model s (LLMs). The repo incl udes examp les of financia l, leg al, and educati onal ass istants, along wit h a diagr am illustr ating the Ag entic RAG archit ecture.

## 🧾 Paper Source  
No paper sourc e mentioned

## 🔍 Method / Approach  
The projec t uses the **LlamaIndex Agent framewor k** to build AI agents that integrate with **Vectara**'s retrieval-augmented generation (RAG) system. The main components include:

- **Vecta ra Tool Factory**: A class that initializes connection s to Vectar a corpu ses using API keys.
- RAG Too ls: These call the fullVectara R AG pipel ine to generate respon ses grounded in dat a from Vectara.
- Multi-LL M Integratio n: Supports various LLMs like OpenAI , Anthro pic, Gemini , GRO Q, etc., allowing flexib le model selection.
- Workflow Suppo rt: Enables custom workflow defini tions via the ` run() ` method to extend agent capab ilities.

The library also supports observabilit y through Arize Phoe nx for monito ring and feedbac k.

## ⚙️ How to Us e  
### Installation  
Install the package using pip:

```bash  
pip install vec tar a-ag entic  
```

#### Setup  
Ensure you have the follow ing prerequisites:
- Vectara accoun t and API key
- Vecta rar corpus with API key access
- Python 3 .10 o r higher
- Open AI or other LLM API keys (optional)

#### Quick Start  
To create a basic AI assistant:

```python  
import os  
from vect ara _ag ent ic.to ols import Vect ara ToolFactory  

vec_facto ry = Vect ara T oo lFactor y(
    vec ta ra_api_key = os.envir onment ['VE CTAR A_API_KEY'],  
    vec tar_a_corpus_ key = os.environ ['VEC TAR A_CORPU S_KEY']  
)  
```
Then, define a query tool with filters:

```py thon  
from p yda ntic import BaseMod el, Fie ld  

yea rs = list(rang e(2 02 1,  2  0 24 ))  
tick ers = {  
    " AAP L ": " Apple Com puter",  
    "...": "...",  
}  

clas s QueryFinanc ialRep ort sArg s(BaseMo del):  
    year : int = Field(..., descri ption="Year of report")  
    ticker : str = Field (... , descr iptio n="Stock ticker symbol")  
``

## ⛔ Citation  
No citati on provid ed