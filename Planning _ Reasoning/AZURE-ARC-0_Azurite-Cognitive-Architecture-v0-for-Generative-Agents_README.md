<!-- Original Repository Metadata
Repository: AZURE-ARC-0/Azurite-Cognitive-Architecture-v0-for-Generative-Agents
URL: https://github.com/AZURE-ARC-0/Azurite-Cognitive-Architecture-v0-for-Generative-Agents
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Autonomous
Summarized on: 2025-07-31 16:13:58
-->

# Azuru Cognitive Architecture V0 forGenerative Agents(0 ⭕)

## 🌐 Repository Link  
https:// github.com/Azure-ARC-O/Azuru-CognitiveArchitecture-V0-forGenerativeAgents

## 💡 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- ** Evidence**:Foundkeywords:cognitive,generativeagents,autonomous  
- Additionalrelevantcategories:Autonomous  

## 📘 Description  
ThisprojectprovidesaprototypepseudocoderepoformodelingacognitivearchitectureforagentsbasedonStanford'sGenerativeAgentspaperandLilianWeng'sarticleonLLM-poweredautonomousagents. Thesourcecodeincludesaclass-basedstructurewithcomponentslikePerception,System,Memoery,System,Emotional,System,Reasoning,System,Resource,System,Agent,andaAgentManager. Thecodeiscurrentlyinadraftstatewithmanymethodsmarkedas"TODO",indicatingthatitrequiresimplementationbasedonspecificrequirements.

## 🧠 PaperSource  
- StanfordGenerativeAgentsPaper: [https://stanford.edu/~jones/papers/generative-agents.pdf](https:// stanford.edu/%7Ejones /papers/generative -agents.pdf)  
- LilianWengArticle: [ https://liliana.weng.github .io/posts/ 2 02 3 -06 -23 -agent / #agent -system -overview ](https:// liliana.w eng.github . io /posts/  2   0 23  -0 6 - 2    3  --a g e n t  -s y s t e m  -o v e r v i e w )

## 🛠️ Method/ Approach  
Thearchitectureemploysaclass-baseddesigntoimplementdifferentcognitivecomponentsofanagent:  
- PerceptionSystem:Processesinputintointernalrepresentationusingdeque.  
- MemorySystem:Managesmemorytypes(Sensory,Short-Term,Long-Term)withSQLitedatabaseintegration.  
 - EmotionalSystem:Trackscurrentemotionandintensity.  
  - Reasoning System:Handlesdecisionmaking,planningactions,reactionstoobservations.  
   - ResourceSystem:Manageavailableresourcesviaadictionary.  
    - AgentMessage:classforhandlingmessageexchangebetweenagents.  
     - Agent:classcombinesallcomponentsandhandlesinteraction,usercommunication,goalmanagement,commandexecution.  
      - AgentManager:Managessetofagents,processesmessages.  

Thesystemisdesignedtobeextendedandcustomizedaccordingtospecificapplicationneeds,withplaceholdermethodsmarkedforfutureimplementation.

## ✅ How toUse  
1. Clone therepository:  
```bash
git clone https:// github .com /AZURE -ARC -0 /Azurite -Cognitive -Architecture -v0 -for -Generative -Agents
```
2. Explore theclassdefinitionsandmethodsignthe`Agent`, `MemorySystem`, `ReasoningSystem`, etc.  
3. Customizeagentsbyaddinggoals,constraints,commands,resourcesvia`Agent`instancemethods.  
4. Use`AgentManager`tocreate,maintain,andsend/receivemessagesbetweenagents.

## ⚙️ Citation  
No citationprovided.