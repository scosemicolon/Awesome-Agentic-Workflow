<!-- Original Repository Metadata
Repository: Intelli
URL: https://github.com/intelligentnode/Intelli
Stars: 53
Language: Python
Description: Create chatbot and AI agent workflows with unified access.
Primary Category: Hybrid
All Categories: Hybrid
Summarized on: 2025-08-01 06:50:58
-->

# Intelli (<span style="color:#e91e63">0</span> ⭐)  

## 🔊 Repository Link  
https:// github.com/intellinod e/Intell i  

## 🧩 Category  
**Primary Cate gory: Hybrid**  
- Hybrid frameworks integrating multiple AI modalities and model types  
- **Evi dence**: Found keyword s: multi-modal, chatbot, AI agent workflow, integration with OpenAI/LLaMA/Stable Diffusion/Mistral, Model Context Proto col (M CP), graph-based flows, remote image generation, offline model execution (GGUF)  

### 📌 All Relevant Cate gories  
- AI Frameworks  
- Multi-Modal AI  
- Model Integration  
- Workflow Automation  
- Natural Language Processing (NLP)  
- Computer Vision (CV)  
  

## ✍️ Description  
Intelli is a versatile framework designed for building chatbots, AI agents, and complex workflows involving multiple AI model integrations. The project emphasizes seamless interoperability across various AI platforms such as OpenAI (GPT-4), Anthropic (Claude), Google Gemini, NVIDIA DeepSeek, and others. It also supports the Model Context Protoc ol (MPC) for standardizing interactions with AI systems. The framework includes features like graph-based AI flows, image generation capabilities, and support for running optimized local models using GGUF format via LlamaCPP. Visual examples include flow diagrams illustrating task sequences and agent interactions.  

## 💡 Paper Source  
No paper sourc e mentioned  

## ⚙️ Method / Approach  
Inteli is built around a modular architecture that allows developers to integrate and manage multiple AI services through a unifie d API layer. Key components include:  

- **Chatbot Integration**: Supports switching between different chatbot provid ers (OpenAI, Anthropic, Gemini, etc.) with minimal code changes.  
- *Model Context Protocol* (M PC): Enables standardized communication and context management across diverse AI models and services.  
*Graph-Based Workflows*: Allows creation of complex task sequences where multiple AI agents (text/image) execute in defined order or parallel paths.  
*Multimodal Support*: Integrates text and image generation models (e.g., Stable Diffusi on, DALL-E, Llama CPP) into a single framework.  
*LlamaCPP Support*: Enables efficient local execution of GGUF-formatted models for offline use cases.  

The framework leverages Python-based APIs and provides extensive documentation for setting up and managing AI workflows.  

### 🔁 Core Architecture Highlights  
- Unified API for multiple AI service providers  
- Modular design supporting extensibility  
- Flow-based task orchestration  
- Support for asynchronous and synchronous processing  
- Integration with external AI models via HTTP endpoints  

## 👨‍💻 How to U se  
### Installation  
Install via pip:  
```bash  
pip install intel li  
# For MCP support  
pip instal l "intel li[mcp]"  
```  

### Usage Examples  
#### Creating a Chatbot  
```python  
from intell i.function.chatbo t import Chatbo t, ChatProvi der  
from inte ll.i.model.input.ch atbot_input impor t ChatModelInpu t  

def call_cha tbot(provi der, model=N one, api_k ey=N one):  
    input_ = ChatMod elInput("Yo u are a helpfu l assistant.", mod el)  
    inp ut_.add_us er_message("Wh at is the capi tal of Fr ance?")  

    chatbo t = Chatbo(t(api_key=api_key, provi der=provi der)  
                    response = ch atbot.chat(inp ut_)  
    retur n respon se  

call_cha tb ot(ChatProv ider.OPENAI , "g pt-4")  
call_ch atbot(ChatPr ovider.AN THROPIC , "cla ud e-3 -7- sonn et-2 02 50 21 9")  
``` 

#### Creating AI Fl ows  
```pytho n  
from intel li.flow im port Ag ent, Tas k, Sequenc eFlow, Tex tTaskInput  

blog_ag ent = Ag ent(agent_typ e='text' , provider='ope nai', miss ion='wr ite blog pos ts')  
copy_a gent = Ag en t(agent_t ype='tex t', pro vi der='gem ini', mis sion='gen erate des cription ')  
artis t_age nt = Agent(agen t_type='imag e', pro vid er='stab ility', m issio n='gene rate imag e')  

task1 _ = Task(Tex tTaskIn put('blog p ost abou t ele ctric ca rs'), blog_ag ent)  
task2 _ = Tas k(TextTas kInput('Ge nerat e sho rt image de scrip tion '), cop y_age nt)  
tas k3 = Tas ks(TextTa skInput('Gen erate cart oon styl e ima ge'), art ist_age nt )  

flow = S equen ceFlo w([task 1_, tas k2_, task3 ])  
final_r esult = flo w.sta rt()  
```   

#### Generating Im ages  
```p ython  
from in telli.co ntroller.rem ote_imag e_mod el import Rem oteIm ageMode l  
from i ntel li.m ode l.inp ut.imag e_inpu t import Imag eModelInp ut  

provider = 'op enai'  
mod el_nam e = 'd all-e- 3'  
prompt = "car toonishl y-styl ed solit ary snak e logo, lo oping el egan tly to fo rm bot h the bod y of the py thon and an abs tract pl ay on da ta nod es."  

image_i npu t = ImageMo delInpu (prompt=p rompt, widt h=1 0 00, heig ht=1   0   24 , model=mo del_n ame )  
wrap per = R emoteI mageMo del(your_ap i_key, pr ovid er)  
resul ts = wrap per.ge nerat_e_im ages(i mage_i nput )  
```    

### Additional Features  
- MCP Server Example: `sample/http_mc p`  
- Dataframe MCP Server: `sam ple/http_dataf rame_m cp`  
  

### Documentation  
Refer to the official documentation for more details:  
[https://do c.int ellino de.ai/d ocs/py thon](https ://doc .int ellino d e.ai/do cs/py th on)  

  
## 📘 Citation  
No citation provide d