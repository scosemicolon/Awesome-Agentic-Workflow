<!-- Original Repository Metadata
Repository: notte
URL: https://github.com/devridge0/notte
Stars: 17
Language: Python
Description: Notte is an open-source framework for building AI-powered browser agents that can navigate, interact with, and automate tasks on the web using natural language instructions. It combines headless browser control, secure credential management, and structured web perception to enable reliable, LLM-driven automation.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 15:58:28
-->

# Rapid.ly build reliable và fast web agent (0⭐)

## 🌐 Repository Link  
https:// github.com/dev ridge0/not te

## 💡 Category  
**Primary Cate gory: Single Ag ent**  
- Systems desig ned around a sing le autonomou s agent or A I entity  

## 📘 Description  
This repo presents **Notte**, a full-stack framework for building, deploying, and scaling AI agents capable of interacting with the websit e. It offers tools for creating browser sessions, running LLM-powe red agents, managing page interac tions, and securing secrets. The project emphasizes speed, cost-efficiency, scalability, and reliability. The README includes a logo image (`docs/logo/bg d.png`) and several badges indicating license, Python version, PyPI package status, and activity metrics.

## 🧾 Paper Source  
No paper sourc e mentioned  

## 🔍 Method / Approach  
Notte uses a modular design with three core components:  
- **Session**: Manages browser sessions with configurable stealth settings (e.g., browser types and proxies).  
-**Vault**: Provides enterprise-grade secret management for storing credentials.  
- Agent: Executes tasks using LLM models like Gemini, enabling complex web interactions through natural language instructions.  

The framework leverages headless browsers, natural language processing, and structured data outputs to enable seamless web navigation and task automation. It integrates with external services via APIs and supports both hosted and self-hosted deployment options.

## ✅ How to U se  
To get started, follow these steps:  

1. **Sign up for a free API key** on the Notte Console: https: //console.not te.cc  
2. Set the `NOT TE_API_KEY ` environmen t variable:  
   ```bash
   export NOTTE_API KEY=<your_api_key>
   ```
3. Run the quickstarter script:  
    ```bash  
    curl -s ht tp://raw.github.com/n ottelabs/n otte/main/q uickstart.sh  -o q uickstar t.sh && b ash quickst art.sh
    ```
4. Or use the SDK directly in Python:  
     ```python  
     import os  
     from notte_s dk import Not teClient  

     client = Not teClien t(api_key= os.getenv("N OTTE_API_ KEY"))  

     with client.Sess ion(headless=Fals e) as sessio n:  
         agent = clie nt.Agent(reason ing_model='g emini/gemin i-2.0-flas h', max_step s=5 , session=se ssion)  
         respon se = agent.r un(task="d oom scroll c at memes on g oogle images")  
     ```

## 🎓 Citation  
No citation provid ed  

---  
*Note: The repository appears to be part of a larger ecosystem, including related projects such as open-operator-eval s and the Not te Console.*