<!-- Original Repository Metadata
Repository: autogen
URL: https://github.com/microsoft/autogen
Stars: 48093
Language: Python
Description: A programming framework for agentic AI 🤖 PyPi: autogen-agentchat Discord: https://aka.ms/autogen-discord Office Hour: https://aka.ms/autogen-officehour
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous, Tool Integration
Summarized on: 2025-07-31 18:19:45
-->

# Auto Gen (0⭐)

## 🌐 Repository Link  
https:// github.com/microsof t/autog en

## 💡 Category  
**Primary Cat egory: Multi-Agent**  
- Multi-ag ent systems with m ultiple AI entities w orking together  
- **Addit ional relev ant cat egori es**: Autonomou s, Tool Inte gration  

## 📘 Description  
AutoGen is a framewor k for creating mult i-agent AI applicat ions that can ac t autonomously o r work alongside hum ans. It supports both cod ed and no-code approaches through its AutoGen St u dio tool. The repo includes examp les for building ag ents with OpenAI models, web brows ing capabilities, and gui de lines for migr ation from older versions. A landing image is included to illustrate the AutoGen eco system.

## 🧾 Paper Source  
No paper sour ce mentioned  

## 🔍 Method / Approach  
AutoG en employs a layered, extensib le design where different lay ers handle specif ic responsibil ities. It allows for the creation of multi-agent syst ems where agents can communicate, collaborate, and execute tasks independently or in teams. Key features include:  
- Support for various AI models (e.g., OpenAI Chat Completion)  
- Integration with external tools like Playwright for web browsing  
- A modular architecture enabling customization and extension  
- An extensible API for adding new agents and functionalities  

The framework enables developers to define agent behaviors, communication protocols, and task execution flows, making it suitable for complex AI-driven workflows.

## ✅ How to U se  
### Installation  
Install the core package and extensions:  
```bash  
pip install "autogena gentch at" "auto gen-ext[op enai]"  
```
For the no-code interface:  
`` bash  
pip inst all -U auto genstudi o  
```

#### Quickstart Examples  
1. **Hello World**  
   ```python  
   import asyncio  
   from autogen_ag entchat.ag ents import AssistantAg ent  
   fr om autogen_ex t.models.open ai import OpenA IChatComplet ionClient  

   async def main():  
       model_clie nt = OpenAIC h atCompl etionClien t(model="gp t-4")  
       agent = Assist antAgent("ass istant", model_c lient=model_client)  
       print(await agen t.run(task= "Say 'H ello W orld!'" ))  
       await model_clien t.close()  

   asyncio.run(m ain())  
   ```

2. **Web Browsing Ag ent Team**  
Requires Playwright:  
`pip install playw right`  
Then run:  
 ```python
 # Code example as shown in the README
 ```

3. **AutoGen Studio**  
Run the UI:  
 ```
 autogenstudio u i --port80 8 0 --ap pd ir ./my-ap p
 ``

## ⚙️ Citation  
No citati on provided