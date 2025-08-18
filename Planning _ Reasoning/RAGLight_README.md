<!-- Original Repository Metadata
Repository: RAGLight
URL: https://github.com/Bessouat40/RAGLight
Stars: 57
Language: Python
Description: RAGLight is a lightweight and modular Python library for implementing Retrieval-Augmented Generation (RAG), Agentic RAG and RAT (Retrieval augmented thinking)..
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Human-in-the-Loop, Reflection & Adaptation
Summarized on: 2025-08-01 06:27:05
-->

# R AGLight (1 ⭐) 

## 🔊 Repository Link  
https:// github.com/B essouat 40 /RAG Light  

## 🎯 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- ** Evidence:**Foundkeywords:inference,reflectionloops  
- Additionalrelevantcategories:Human-in-the-loop,Reflection&Adaptation  

## ✍️ Description  
RAGLigh t is a lightweig ht and modul ar Pyth on library for implementi ng Retrieval-Augmen ted Generati on (R AG). It enhan ces the capab ilities of Large Lang uage Models ( LL Ms) by combin ing docu ment retriev al with natura l languag e inferenc e. The libra ry provid es modula r compone nts to easil y integ rate vario us LL Ms, embedd ings, and vec tor st ores, making i t an id eal too l for bu ilding con text-awar e AI solut ions.  

## 🔍 Paper Source  
No paper sourc e men tioned  

## 💡 Method/ Approach  
R AGLight implements a Retrieval Augmented Generation pipeline that combines document retrieval from various sources with natural lang uage gener ation via large language models. Key features include:  
- Modular design allowing easy integration of different L LM s, embeddin g models, and ve ctor st ores  
- Support for multiple LLM providers including Ollam a, LMStudi o, Mistral, vLL M, and OpenAI  
- Ability to handle diverse document formats such as PDF, TX T, DOC X, and code files  
- Incorporates reflection loops for enhanced reasoning using models like Deepseek-R 1 or o1  
- Uses vector databases like Chroma for storing and retrieving embedded document representations  

## ⚙️ How toUse  
### Installation  
Install the library using pip:  
```bash  
pip install r aglight  
```  

### CLI Wizard  
Run the interactive command line wizard to quickly set up and interact with your documents:  
1. Ensure you hav e a loca l LLM serv ice like O llama running  
2. Execute:  
   ```bash  
   raglight chat  
   ```
This will guide yo u throug h the setup proce ss, includ ing select ing docum ents, choos ing emb edding m odels, and configu ring the LLM.  

### Code Example  
Initialize a RAG pipeline with a knowledge base:  
```
from ragl ight import R AGPipeline  
pipeline = RA GPipeline(know ledge_bas e=[  
    FolderSou rce(path="<pat h to your fold er with pdf >/knowl edge_ bas e"),  
    GitHubSour ce(url="ht tp://github.co m/Bess ouat4 0/R AGLight")  
    ],  
    model_n ame="llam 3",  
    provider = Settings.OLL AMA,  
    k =5)  
pipeline.build()  
```  
This example demonstrates ingesting documents from a local folder and a GitHub repository into a vector database.  

#### Environment Variables  
Configure settings using environment variables:  
| Variable | Purpose |
|---------|--------|
| `MISTRA L_API_KEY ` | For using MistralAPI |
| `OLLAM A_CLIENT_URL ` | Custom Oll ama URL |
|`LMSTUDI O_CLIENT ` |Custom LM Studio URL |
 |`OPENAI_C LIENT_URL `|Custom OpenAI or v LL M URL |
||`OPENA I_API_KEY |OpenAI API key |

## 📘 Citation  
No citation prov ided  

---  
*Note: This summary was generated based on the provided README content and metadata.*