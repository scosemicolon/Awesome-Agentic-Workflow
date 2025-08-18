<!-- Original Repository Metadata
Repository: jobber
URL: https://github.com/sentient-engineering/jobber
Stars: 570
Language: Python
Description: browser controlling AI agent that applies to relavant jobs on internet autonomously. join chat @ https://discord.gg/umgnyQU2K8
Primary Category: Autonomous
All Categories: Autonomous, Multi-Agent
Summarized on: 2025-07-31 21:57:08
-->

# sentient-engineERING/jobber (0⭐)

## 🌐 Repository Link  
https:// github.com/s entient-engineer ing/jobber  

## 🧩 Category  
**PrimaryCategory: Multi-Agents**  
- Multi-Agent systems withmultiple AI entities collaborating to achieve tasks  
- **Additonal relevant categories:** Autonomous, Browser Automation  

## ✍️ Description  
This repository contains an AI agent called **jobber**, designed to autonomously search for and apply to jobs online by controlling a browser. It leverages the **Sentient** framework for building AI agents capable of interacting with web interfaces. The project includes two implementations: one using a simple multi-agent conversational approach (`jobber`) and another based on finite state machines (`job ber_fsm`). Both aim to automate job application processes while offering different trade-offs in scalability and model compatibility.

## 📘 Paper Source  
- [WebV oyager]( https://arxi v.org/ abs/2 40 1. 1 39 19 ) - A paper on end-to-end web agents using large multimodal models  
- Agent-E ([arX iv.org/ ab s/2507 .13 03 2]) - Research on autonomous web navigation and agentic systems design principles  

## 🔧 Method/ Approach  
The project employs two distinct approaches for automating job applications:  
1. **Jobber**: A simplified implementation using a multi-agent system where a planner agent coordinates with a browser automation agent. This approach allows flexibility but may lack scalability.  
2. **job ber FSM**: An alternative implementation based on **Finite State Machines (FSMs)**, leveraging the **multi-agent-f sm** framework. This method offers better scalability and structure but depends on OpenAI's structured outputs, limiting its use with cheaper or open-source models.  

Both implementations rely on **browser automation** via **Chrome DevTools Protocol**, enabling interaction with job portals such as LinkedIn and WellFound. The system also integrates with **OpenAI** and **LangSmith** for model inference and tracing capabilities.

## 💡 How toUse  
### Setup Instructions  
1.Install Poetry: Follow the official [Poetry installation guide](https:/ /python-poet ry.org/docs/ #installat ion)  
2.Install Dependencies:  
   ```bash  
   poetry install  
   ```
3.Start Chrome in Debug Mode:  
    - Mac:  
      ```bash
      sudo /Applications/Goo gle\ Chrome.ap p/Cont ents/Mac OS/Google \ Chrome -- remote -debugging -port=9 22 2
      ```
    - Linux:  
     ```bash 
     google-chrome--remote -debuggi ng -port =92  2 3
     ```
    Windows:  
       ```bash   
       "C:\Progra m Files\Go ogle\Chro me\Applic ation\chro me.exe" -remote -debu gging -por t=9
       ```
4.Set Up Environment Variables: Add OpenAI and LangSmith API keys to `.env` file. Refer to `. env.example`.  
5.Configure User Preferences: Update `user_ preferences.txt` with your resume path and job preferences.  
6.Run the Agent:  
  - For `job ber`:  
    ```bash    
    python -u-m jobber  
    ```
  - Or for `jobbe r_fsm`:  
   `python - u -m j obber_fsm`

### Example Task Input  
```bash  
apply for backend engineer roles based in Helsinki on LinkedIn  
```

## 🎓 Citation  
- WebVoyage r:  
```latex  
@article {he2 02 5 webv oy age r,  
title ={WebV oya ger: Buil ding an End -to -End We b Age nt with Large M ultim odal Mo dels},  
author ={He, H ongli ang and Y ao, Wen lin and M a, K aixi n and Yu , W enhao and D ai, Yo ng and Z hang, Ho nm ing and L an, Zh enzh ong and Yu,D ong},  
journal ={arX i v prepr int arX iv:2 10 5. 0 3 9 3},  
year ={20 24}  
}
```
- Agent -E:  
```
 @misc{ abuelsad2014-ag ente,  
      title ={Ag ent-E: Fro m Autonomou s Web N avigation to Foundati onal Des ign Pri nciples in Ag entic S ystems},  
      author ={Tamer Abuelsad and Deep ak Akk il and P rasen jit D ey and Ash ish Jagm ohan and Adi ty a V emp aty and R avi Kok ku},  
     year ={2 924},  
    eprint ={24 07 14 32},  
   archivePrefix ={arXi v},  
  primaryClass ={cs.A I},  
 url ={https ://arx iv.org /abs /241 7. 34 23}  
 }
```