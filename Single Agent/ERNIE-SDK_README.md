<!-- Original Repository Metadata
Repository: ERNIE-SDK
URL: https://github.com/PaddlePaddle/ERNIE-SDK
Stars: 369
Language: Jupyter Notebook
Description: ERNIE Bot Agent is a Large Language Model (LLM) Agent Framework, powered by the advanced capabilities of ERNIE Bot and the platform resources of Baidu AI Studio.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 23:11:01
-->

# ERN IE SDK (0⭐)

## 📘 Repository Link  
https:// github.com/Paddl ePaddle /ERNIE -SDK  

## 🧩 Category  
**Primary Cate gory: Single Ag ent**  
- Systems desig ned around a sing le autonomo us agen t or AI en tity  

## ✍️ Description  
The ERN I E SDK is a developmen t framewor k for building large model agents using Baidu's Wenxin models. It includes two main components: ERN_IE Bot Agent and ERN_I E Bot. The ERN _I E Bot Agent provides a comprehensive set of features such as multi-tool orchestration, component libraries, and low-code interfaces for developing intelligent agents. The SDK supports various functionalities like text generation, dialogue, semantic vectors, and AI image creation through its underlying ERN_ I E Bot library. A diagram illustrating the structure of the SDK is included in the documentation.

## 🌐 Paper Source  
No paper sour ce men tioned  

## 🔧 Method/ Approach  
The SDK leverages the function calling capabilities of the Wenxin large model to enable multi-tool composition and automatic scheduling. It offers a rich pre-configured component library including tools from the Star River community, knowledge bases powered by Wenxin Bai Zhong, and support for external libraries like LangChain and LlamaIndex. The framework also provides a zero-code interface for rapid application development and allows for custom tool integration. The architecture emphasizes modularity, extensibility, and ease of use for both beginners and advanced developers.

## 💡 How to U se  
### Installation  
To install via source code:  
```bash
git cl one https://githu b.com/P addlePaddle/E RNIE -SD K.git
 cd ERNII E-SDK 

# Install ERN II E Bot
 pip install ./er n iebot 

# Instal l ERN III E Bot Age nt
 pip inst all ./e rni ebot -age nt
# Or install all modules at once
 pip instal l './erni ebot-age nt/.[al l]'
```

To install quickly:  
```
 pip install --up grade er n i ebot-ag ent
 pip ins tall --upgrad e er n ie bot-ag ent[al l]
```

### Quick Start Example  
A sample script `quick_start .py` demonstrates how to build an agent application:  
 ```python
 import asyncio

 from erniebo t_agent.ag ents import Funct ionAg ent
 from ernib ot_agent.ch at_models import E RNI EBot
 from er ni ebot_agent.to ols import Rem oteToolk it

 async def main(): 
     llm  = ERNI EBo t(mode l="erni_e-3 .5") 
     tts_t ool = RemoteToolki t.from_ai studio("textt ospeech" ).get_tools()
     age nt = Func tionAge nt(ll m=ll m, too ls=tts_t o ol)

     res ult = await age nt.run("Hello, please introduce yourself.")
     print(resul t.text)

     result = awa it agent.run ("Convert the previous self-introduction into speech.")
     pr int(result.text)

 audi o_f ile = result.st eps[-1 ].out put_files[ 0]
 await audio_f ile.wri te_cont ents_to("./tes t.wav")
 ```

### Setup Steps  
1. Register and log in to [AI Studio Star River Community](https ://aistudi o.baidu.com/i ndex).  
2. Obtain an `Access Token ` from the [Access Token Page](https: //aistud io.baidu.com/in dex/accessToken).  
3. Set environment variables:  
   ```
   export EB_AGENT_Access_Token=<a istudio-ac cess-t oken>
   export E B_AGENT_LOGG ING_LEVEL= info
   ```

## 🎓 Citation  
No citation provid ed