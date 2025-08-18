<!-- Original Repository Metadata
Repository: SkillWeaver
URL: https://github.com/OSU-NLP-Group/SkillWeaver
Stars: 91
Language: Python
Description: SkillWeaver is a framework to enable web agent self-improvement through environment exploration and skill synthesis.
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation
Summarized on: 2025-08-01 03:44:18
-->

# Open AI API (⭐ 0)

## 🌐 Repository Link  
https:// github.com/ OSU- NLP- Group/ SkillWeaver  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Autonomous systems capableof independentoperation  
- Self-improvingagents throughskill discoveryand execution  
- Plug-and-playAPIs for enhancedcapabilities  

## ✍️ Description  
SkillWeavers is a **skill-centric framework** designed to enable web agents to **self-improve** by autonomoulsy discovering, executing, and refining reusable skills. The framework allows agents to synthesize these skills into APIs, which can then be used iteratively to expand their capabilities. The project includes a demo video showing the agent performing tasks on websites such as Reddit.  

The system supports both standard browser-based execution and an experimental integration with the **Browser- Use** platform, allowing for extended action spaces.  

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method / Approach  
Skill Weaver employs a **self-learning paradigm** where agents autonomously explore websites, discover skills, execute them for training, and refine those skills into robust, reusable APIs. Key components include:  

- **Skill Discovery**: Automatically identifies actionable patterns on websites.  
- **Execution & Practice**: Executes discovered skills repeatedly to improve reliability.  
    - Uses **LLMs** (e.g., GPT-4O) for decision-making and task planning.  
        - Supports both OpenAI and Azure-hostED models.  
            - Requires configuration via environment variables (`OPENAI_API KEY`, `AZURE_OPEN AI_*`).  
- Synthesis: Converts practiced skills into **lightweight, plug-in APIs**, stored in a knowledge base.  
                - These APIs can be reused across different tasks and environments.  
                    - Example: `kb_post` for Reddit-related tasks.  
                        - Knowledge base paths are customizable via command-line arguments.  
                            - e.g., `--knowledg e-base-path-prefi x`.  
- Integration: Experimental support for **Browser Use** enables extending existing agents' action spaces using synthesized skills.  

Architecture relies on **Playwright** for browser automation and Python for scripting.  

### Core Workflow:
1. Agent explores a website to discover skills.  
2. Skills are executed and refined through iterative practice.  
3. Refined skills are distilled into APIs and stored in the knowledgebase.  
4. APIs are reused in future tasks to enhance agent capabilities.  

---

## 🛠️ How toUse  
### Installation  
1. Create a virtualenvironment:  
   ```bash
   conda create - n skillweave r python= 3 .10  
   con da activate skillw eaver  
   pip install - r requirements.txt  
   playwright install  
   ```

### Configuration  
Set up required environment variables:  
```bash  
# OpenA I API  
export OPENA I_API_KEY =<your_open ai_api_key>  

# Optional: Azure-host ed OpenAI model  
export AZUR E_OPENAI =1  
export A ZURE_OPENA I_gpt -4o _ENDPOINT =<endpoint>  
export AUZURE_OPEN A I_g pt -4 o _API_KEY = <endpoint API ke y>  
```

---

### Running a Demo  
#### Standard Mode  
``` bash  
python - m skillweav er.attempt_tas k <start -url> <tas k> [...] options  
```
Example:  
````bash  
python –m skillw ea ver.attempt_ta sk __RE D D IT__ "Pos t to the gam ing forum to a sk about the bes t games of th e year" ––knowl edge -base -path -prefix skill_libr ary/redd it/reddi t_kb_post  
``

#### Browser- Use Mode  
For Browser-Us e integration:  
 ```bash  
 python -m ski llweaver. attemp t_task_b rowser_u se <start_url > <task > [...] opt ions  
 ```

Example:   
```bash   
python -n m skillw ever.attem pt_task_br owser_us e __RE DDIT__ “Post to th e gaming fo rum to ask ab out the bes ts games of t he year” ––kno wledge -base-p ath-pre fix skill_l ibrary/redd its/redd i t_kb_pos t  
``  

---

### Arguments Overview  
| Argument | Description |
|---------|-------------|
| `start - url` | Starting URL; special prefixes like `__RED DIT__` trigger pre-configured logins |
| `task` | Task description to be completed |
| `-agent-l m-name` | LLM name (default: `gp t-4 o`) |
|`--max -steps` | Maximum number of actions allowed (default : 1 0 ) |
| --knowledge -base-path -prefix | Path to skill APIs (e .g., `logs /explore -reddit -gpt4 o /iter_ 79 /kb_post`) |
|--headless | Run in headles s mode |

---

## ⚙️ Citation  
No citationprovided