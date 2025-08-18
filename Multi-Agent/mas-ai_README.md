<!-- Original Repository Metadata
Repository: mas-ai
URL: https://github.com/shaunthecomputerscientist/mas-ai
Stars: 16
Language: Python
Description: Open Source Multi Agent System Framework for building ai agents that solves complex tasks.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Single Agent, Orchestrated
Summarized on: 2025-08-01 16:26:12
-->

# MAS_AI: Multi-Agent System Framework  (0 stars)

## 🌐 Repository Link  
https:// github.com/shau nthe computerscientist /mas-ai  

## 🧩 Category  
**PrimaryCategory: Multi Agent**  
- Multi-Agent systems withmultiple AI entitiesworkingtogether  
- ** Evidence**:Foundkeywords:multi-agent,agentnetwork,orchestrat edmulti-agentsystem  
- Additionalrelevantcategories:SingleAgent,Orch estrated  

## ✍️ Description  
MAS AI is apowerfulframeworkforbuildingscalable,intelligentmulti-ag entsystems withadvancedmemorymanagementandflexiblecollaborationpatternsusinglanggraph. It supportsbothstandaloneagentsandcomplexmulti-ag entsystems, offeringdifferentagentarchitectures,robustmemorymanagement,multiplecoordinationworkflows,andsupportforvariousLLMproviders. Theprojectincludesfeatureslikeagentmemory,componentmemory,multi-agentmemory,loophandling, andsupportforcreatingcustomtoolswithRedisintegration.  

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
MASAIemploysa modularagentarchitecturewhereeachagenthasdistinctcomponents( Router,Reflector,Evaluator,Planner.Executor,Refle ctor) that collaborate to achievethespecifiedgoals. Theframeworksupports:  
- MultipleLLMcategories (OpenAI,Gemini,A nthropic,Groq,Ollama,HuggingFace)  
- Granularmodelconfigurationvia`model_config,json`file  
- Advancedmemorymanagementacrossagents,SystemsandExtendedStores  
- Loop handling feature to preventinfinite loops during execution  
- FlexibleworkflowdesignincludingSequential,Hierarchical, andDecentraliz edworkflows  
- Orchestrat e dMulti-AgentNetworks (OM AN) for complextask coordination  

The system leverageslanggraph for building and managingmulti-agent interactions.  

 ## 🛠️ How toUse  
### Installation  
1. Clone the repository:  
   ```bash  
   git clone https:// github. com/shaunt hecomputerscient ist/mas -ai  
   cd mas- ai  
   ```

2. Set up environment variables in `.env`:  
   ```
   OPENAI_API KEY="your openai api key"  
   HUGGING FACEHUB API TOKEN="your huggingface api key"
   GOOGLE API KEY="y our google api key "
   ANTHROPIC API KEY= "your anthropic api key "  
   OLLAMA BASE URL= "y our ollama base url "  
  GROQ API KEY = "your groq api key "

   ``

3. Create `model_conf ig.json` in therootdirectory:  
```json
{
    " all ": {
        " router ": { "model _name": " gemini -2. 0 -flash -00 1", "category ": "gem ini "},
        " evaluator ": { 
            " model _name ": " gemi ni -2 .0 -fl ash -0 01 ", "category ":" gemi n i "}, 
        " reflector ": {  
            " mod el _n ame ": " g emi ni-2 . 0-fl ash - 002 ", "cat egory ": "gemi ni " }, 
        ...
    },
    " researc h_agent ": {
       ... 
    }
}
```
4. Run the application according to the workflow examples in the documentation.  

### Usage Examples  
- Define agent configurations in `mode l_config.json`.  
- Implement custom tools with Redis support.  
- Use predefined workflows like Sequential, Hierarchical, or Decentralized.  
  

## ⚙️ Citation  
No citationprovided