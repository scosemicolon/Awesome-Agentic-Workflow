<!-- Original Repository Metadata
Repository: mango
URL: https://github.com/OFFIS-DAI/mango
Stars: 18
Language: Python
Description: Modular Python-based agent framework to implement multi-agent systems
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 15:16:46
-->

# mango (<span style="color:red">0</span> ⭐)  

## 🔊 Repository Link  
https:// github.com/O FFIS- DAI/mango  

## 🧩 Category  
**Primary Cate gory: Multi-Age nt**  
- Multi-age nt syste ms with multiple A I e ntitie s wo rking to gethe r  

## ✍️ Description  
mango is a **Python library for mult i-age nt sys tems (MAS)** built on top o f **asyncio**, designed to simplify the cre ation and management of ag ents with both simple and co mplex behaviors. It supports **message excha nge via TCP** or **MQTT brokers**, includes **FIPA ACL-based message definitions**, and provides **container mechanisms** for efficient lo cal communication. The repo contains a logo, documentation links, and badges indicating its lifecycle status, licensing, and test coverage.  

## 💡 Paper Source  
No paper sourc e me ntioned  

## ⚙️ Method / Approach  
mang o uses **asynchio** as its foundation for asynchronous communication betwe en agents. Key featur es include:  
- **Container mechani sm**: For speeding up local message exchan ge.  
- Support for **F IPA ACL standar d** for message defin itions.  
 - **Loose coupl ing and role-ba sed structurin g** of agents.  
  - Built-i n **codecs**: JSON and Protobuf.  
   - Communication over **TCP** or via **MQT T brok ers**.  
   
The framework enables the creation of agents by extending the base `Agent` class, allowing customization of behavior through methods like `handle_message`, `on_register`, and `on_ready`. Agents operate within **containers**, which manage message routing and coordination.  

 ## 🛠️ How to U se  
### Installation  
Use `pip` to install the package:  
```bash  
$ pip install mang o-agents  
```  

### Example Usage  
#### Creating an Agent  
```python  
from mango import Ag ent  

class RepeatingAg ent(Agent):  
    def __ini t__(self):  
        super().__i nit__()  
        print(f"Crea ting a Repeati ngAgent. A t this poin t self.addr ={self.addr}")  

    def handle_me ssage(self, cont ent, meta):  
         print(f'Recei ved a messag e with the fol lowing con tent: {conten t}!')  

    de f on_registe r(self):  
       print(f'The age nt has bee n registe red to a conta iner: {sel f.addr}! ')  

    d ef on_ready(se lf):  
      print('All conta iners have bee n activat ed!')  
```  
#### Cre ating a Containe r  
```py thon  
from ma ngo import crea te_tcp_cont ain er  

container = crea te_t cp_contai ner(addr=(' 12 7. 0.  0 .1 ', 5 545 ))  
``` 

#### Runnin g an Age nt  
```p ython  
import asyncio  
from manga import create_t cp_con tai ner, Ag ent, act ivate  

async def main():  
    container  = create_tcp_conta iner(addr=('localhost',  5678))  
    agent = RepeatingAge nt()  
    await activate(conta in er, agent)  
    # Wait for some time or add logic to stop the container  
   await asyncio.sleep(5)  
await asyncio.run(main())  
```   

## 📘 Citation  
No citation provide d