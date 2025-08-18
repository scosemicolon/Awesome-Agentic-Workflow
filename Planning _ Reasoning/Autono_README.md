<!-- Original Repository Metadata
Repository: Autono
URL: https://github.com/vortezwohl/Autono
Stars: 209
Language: Python
Description: A ReAct-Based Highly Robust Autonomous Agent Framework.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent, Autonomous
Summarized on: 2025-08-01 00:38:31
-->

# Autorno (0⭐)

## 🌐 Repository Link  
https:// github.com/v ortezwo hl/A utono

### 🏴‍☠️ Note: The repository link appears to have incorrect formatting (spaces in the URL). The actual link should be:  
https:/ /github.com/ vort ezwohl/ Autono

---

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- **Additionalsignificantcategories**: Multi-Agent, Autonomous  

---

## ✍️ Description  
Autono is a highlyrobustautonomousagentframeworkbasedontheReActparadigm,designedtosolvemultistepcomplextasksbycombiningadaptive decisionmakingwithmulti-agentscollaboration. It supports theModelContextProtocol(MCP), enabling flexibleactionspacexpansionthroughmodulardesignandexternaltoolintegration. Theframeworkintroducesinnovativestrategieslikeprobabilisticpenaltymechanismfortimelyabandonmentandmemorytransferforshareddynamicmemoryamongagents.

---

## 💡 Paper Source  
- [ResearchPaper](https:/arxiv. org/abs /25 04 .04 65  0): *Autono:AReAct-BasedHighlyRobustAutonomousAgentFramework*  
- Author: Zih ao Wu  
- Year:  2 02 5  
- ArchivePrefix: arX iv  
- PrimaryClass: cs.MA  
- EPrint:  arX  iv:25   0 4. 0   46 50  

---

### 🧠 Method/ Approach  
The framework employs the **ReAct paradigm**, combining **Reasoning + Action** to enable robust autonomous decision-making. Key innovations include:

- **Timely Abandonment Strategy**: Dynamically adjusts the likelihood of abandoning a task using a probabilis tic penalty mechanism, balancing exploration and exploitation.
- **Memory Transfer Mechanism**: Enables agents to share and update memories dynamically, facilitating collaborative problem-solving.
- Modular Design: Supports extensibility via external tools and integrates with the **Model Context Protocol (MCP)** for flexible action-space expansion.
- Adaptive Execution: Agents generate next actions based on previous trajectories rather than fixed workflows, increasing robustness in dynamic environments.

---

### ⚙️ How toUse  
#### Installation  
Currently, no direct installation instructions are provided. However, the framework likely requires Python dependencies and integration with supported models like `gpt4o`, `qwenplus`, and `deepseekv3`. Users may need to clone the repository and set up the environment manually.

#### Usage Example  
To utilize the `MCPAgent`, follow these steps:

1. Clone the repository:  
   ```bash
   git clone https:// github. com/ vorte zwohl /Autono
   ```

2. Set up the required environment and install dependencies.

3. Initialize and configure the `McPAgent` as per the documentation in the `i18` folder.

4. Execute tasks using the framework’s API, leveraging the support for multi-step and error-prone tasks.

#### Key Commands  
- `run_agent.py`: Likely entry point for running agents.
- Integration with MCP allows for custom action definitions and context sharing between agents.

---

#### 📖 Citation  
If you incorporate the `Autono` framewor k into your researc h, please cite it as follows:

```b ibtext
@ article{ wu20 25 autono,
 author = { Zih a o Wu },
 title = { Autono:  A ReAc t-Based Highly Ro bust Autonomous Ag ent Framew ork },
 journal = { arX i v preprin t },
 year = { 2   5 },
 eprint =  {  5 4  6  45  }, 
 archivePrefix =  {
 primaryClass =  cs.M A },
 url = { https ://arxi v.org/ abs /2  3  1  7 }
}
```

```bib text
@ software{ Wu _Autono_ 2     5,
 author  = { Wu, Z ihao },
 license = { GPL -3.  9 },
 month = apr ,
 title =  {{ Autono }},
 url =  https
``` 

> Note: Some parts of the citation appear incomplete or corrupted. Ensure to reference the full paper from [arX iv: 546450](https: //arxiv .org /abs / 23 17 ). 

---

## 🔒 License  
The project uses the **GPL- 3 .0** license, indicating it is open-source and freely distributable under certain conditions.