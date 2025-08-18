<!-- Original Repository Metadata
Repository: redel
URL: https://github.com/zhudotexe/redel
Stars: 83
Language: Python
Description: ReDel is a toolkit for researchers and developers to build, iterate on, and analyze recursive multi-agent systems. (EMNLP 2024 Demo)
Primary Category: Human-in-the-Loop
All Categories: Human-in-the-Loop, Multi-Agent, Autonomous
Summarized on: 2025-08-01 04:12:02
-->

# ReDeL (0 stars)

## 🌐 Repository Link  
https:// github.com/ zhud otexe / redel  

## 🧩 Category  
**Primary category: Human-In-The-Loop**  
- Systems that require human participation or feedback during execution  
- **Other relevant categories:** Multi-Agent System, Autonomous Agent Framework  

## ✍️ Description  
ReDel (Recursive Delegation of Large Language Models) is a framework designed for building, iterating on, analyzing, and visualizing recursive multiagent systems powered by large language models (LLMs). It provides a modular, event-driven architecture with bundled visualization capabilities, enabling both interactive debugging and programmatic experimentation. The framework leverages the Kani framework for robust integration with modern LLM APIs like OpenAI. Key features include granular logging, customizable delegation strategies, and a web-based interface for real-time interaction and replay of past sessions.

## 📘 Paper Source  
[Paper Reference](https:/ / aclanthology .org / 2 02 4 .emnlp - demo .17 / )  
- A paper titled "ReDel: Recursive Delegation for Multi-Agent Systems" presented at EMN LP 24 as a demonstration.  

## 🔧 Method/ Approach  
ReDeL employs a **recursive delegation model**, allowing agents to dynamically assign tasks to other agents within a system. The architecture supports multiple LLM instances, each potentially responsible for different roles or functions. The system is built around three core components:

1. **Modularity**: Users can define custom tools, delegation strategies (e. g., which agent handles which task), and logging mechanisms.
2. **Event-Driven Architecture**: Events are emitted throughout the system lifecycle, enabling real-time monitoring and analysis via centralized logging.
3. **Visualization**: A web-based GUI allows users to visualize agent interactions, debug behavior, and replay historical sessions.

The framework is written in pure Python and uses the KANI engine for interacting with LLM providers such as OpenAI.

## 💡 How to use  
### Installation  
Ensure Python ³.1 0+ is installed. Run the following command to install Redel:

```bash
pip install "re del[ all ] @ git + https:// github .com / zh udot exe / re del .git @ main "
```

To launch the web visualization server:

``` bash
OPENAI_API KEY="..." py thon - m red el .server
```
Replace `"..."` with your actual OpenAI API key.

### Example Usage (Programmatic)  
```python  
import asyncio  
from k ani import Chat Role  
from kan i .engines .openai import Op enAIEngine  
from red el import Re Del, events  
from re del.tools .browsing import Br owing  

engine = Op enAIEngine( model="g pt-4 ", temperatur e=0 .8, t op_p= 0 .95 )

ai = R edel(  
    root_ engine=engine,  
    delegate_ engine=en gine,  
     title="Air speed of a sw allow",  
    tool_ configs={  
        Br owing: { "alw ays_in clude ": Tru e },  
    },  
)

async def ma in():  
    async fo r event in a i.qu ery("Wha t is the ai rspeed veloci ty of an unl aden sw al low ?"):  
        if isinst ance(event, event s.R ootMessage) an d event .msg .role == Chat Role.ASS ISTANT:  
            if eve nt .msg.text:  
                prin t(eve nt .ms g.text)

asyncio .run(m ain())
```
This example demonstrates querying an LLM about the air speed of an unspecified swallow using the ReDe L framework.

## ⚙️ Citation  
No direct citation provided in the README. However, the framework is associated with a paper published at EMNL P 2o24, which should be cited accordingly. For proper academic referencing, consult the paper details at [EMNLP 2oo4 Demo Paper](https :// acl antholo gy .org/2 2 o24 .e mn lp -d emo .1 7 / ).