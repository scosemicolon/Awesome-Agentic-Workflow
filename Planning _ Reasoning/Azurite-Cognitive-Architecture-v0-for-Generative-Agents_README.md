<!-- Original Repository Metadata
Repository: Azurite-Cognitive-Architecture-v0-for-Generative-Agents
URL: https://github.com/AZURE-ARC-0/Azurite-Cognitive-Architecture-v0-for-Generative-Agents
Stars: 8
Language: Python
Description: Prototype Psudeocode Repo for project developments based on standfords Generative agents paper and lilianwengs article on LLM Powered Autonomous Agents
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Autonomous
Summarized on: 2025-08-01 23:44:28
-->

# Azuru Cognitive Architecture V0 forGenerative Agents(0 ⭕)

## 🌐 Repository Link  
https:// github.com/Azure-ARC-O/Azuru-CognitiveArchitecture-v0forGenerativeAgents  

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- ** Evidence**:Foundkeywords:cognitive,generativeagents,autonomous  
- Additionalrelevantcategories:Autonomous  

## ✍️ Description  
ThisprojectprovidesaprototypepseudocodefoundationfordevelopingcognitivearchitecturesbasedonStanford'sGenerativeAgentspaperandLilianWeng'sarticleonLLM-poweredautonomousagents. Itincludesaclass-basedstructurethatmodelsthekeycomponentsofanintelligentagent,suchasPerception,System,Memoery,System,Emotional,System,Reasoning,System,Resource,System,Agent,messagehandling,andaManagerformanagingmultipleagents. Thecodeiscurrentlyinadraftstatewithmanymethodsmarkedas"TODO"requiringimplementation.  

## 🔍 PaperSource  
- StanfordGenerativeAgentspaper: [https://stanford.edu/~jones/papers/generative-agents.pdf](https:// stanford.edu/%7Ejones /papers/generative -agents.pdf)  
- LilianWeng'article: [ https://lil ianweng .github.io /posts /20 23 -06 -23 agent /#agent -system -overview ](https:// lilian weng .git hub.io /post s /2 02 3 - 06  -2  3 agen t / #ag en t - sy st em - ove rvi ew )  

## 💡 Method/ Approach  
Thearchitectureemploysa modulardesignwithseparateclassesrepresentingdifferentcognitivefunctions:  
- PerceptionSystem:Processesinputintointernalrepresentationusingdeque  
- MemorySystem:Maintainssensory,short-term,long-termmemoryviaSQLite  
- EmotionalSystem:Trackscurrentemotionandintensity  
- Reasoning:System:Handlesdecisionmakingandactionplanning  
- ResourceSystem:Managesavailableresources  
- Agent:classcombinesallcomponentstoimplementautonomousbehavior  
- Messagehandling:Supportscommunicationbetweenagents  

TheapproachfocusesonbuildingafoundationforLLM-drivenautonomousagentswithplanningandreasoningcapabilities,thoughmanyfeaturesarestillunderdevelopment.  

 ## 🛠️ How toUse  
1. Clone therepository:  
```bash  
git clone https:// github .com /AZURE -ARC -0 /Azurite -Cognitive -Architecture -v0 -for -Generative -Agents  
```
2. Createinstancesofthe`Agent`classusing`AgentManager`:  
```python  
from agent import AgentManager  
manager = AgentManager()  
agent = manager.create_agent("my_agent")  
```  
3. Customizeagentsbyaddinggoals,constraints,commands,orresources:  
 ```python  
 agent.set_goal("complete task X")  
 agent.add_resource("energy", 100)  
 ```  
4. Interactwithagentsbysendingmessages:  
```

agent.send_message("Hello, I need help with task Y")
```

## 📘 Citation  
No citationprovided. For academicuse,pleasecite theoriginalpapers referenced in theREADME:  
1\. StanfordGenerativ eAgentsPaper: [Jones et al., 2 22](https:/ /stanford .edu /~jones/ papers/generative- agents.pdf)   
2\. Lilian Weng's Article: [Lilian Weng, 2o23](https ://lilian weng.git hub.io/posts /2o 2 -0 6 - 29 /agent /)