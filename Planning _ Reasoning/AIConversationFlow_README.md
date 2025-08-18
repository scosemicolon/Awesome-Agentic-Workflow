<!-- Original Repository Metadata
Repository: AIConversationFlow
URL: https://github.com/TonySimonovsky/AIConversationFlow
Stars: 14
Language: Python
Description: AI Conversation Flow provides a framework to create anti-agents to build complex non-linear LLM conversation flows, that are composable, controllable and easily testable.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 17:59:46
-->

# AICommunicationFlow (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/Tonysimonovsky/AICoversationFlow  

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  

## ✍️ Description  
AIConversationFlow is a Python library designed to manage complex, non-linear conversations with large language models (LLMs). It enables the creation of composable and controllable conversation flows by abstracting away the complexity of handling multi-stage interactions. The library supports both user-driven and AI-driven transitions, allowing developers to define custom completion conditions for each step in the conversation flow.

## 📘 Paper Source  
No paper sources mentioned  

## 💡 Method/ Approach  
The library introduces two core classes: `MacroFlow` and `Microflow`, which enable modular construction of conversational workflows. 

- **MacroFlow** manages the overall conversation structure, executing a sequence of `MicroFlows` in order.
- **MicroFlow** handles individual interaction steps, supporting two types:
  1. Completion via user input (`answer`).
  2. Completion determined by an external LLM evaluation (`llm_reaoning`), where a secondary LLM assesses whether the flow should proceed.

The system emphasizes composability, controllability through conditional transitions, and testability by decoupling logic from AI responses.

## ✅ How toUse  
To use the library, follow these steps:

1) **Installation**:  
Currently, no explicit installation instructions are provided. The repository appears to be in an early stage, so direct usage from the source may be necessary.

2) **Example Usage**:  
```python
from ai_conversation_flow import MacroFlow, MicroFlow  

# Initialize a MacroFlow with a general system prompt
macro_flow = MacroFlw("Youareaninterviewer,collectinginformationfromtheHuman(User).CollectthedatamentionedbelowfromtheUser.")

# Define a MicroFlow for collecting job information
micro_flow_collect_info_jobs = MicroFlw(
    nam="collect_inf_jobs",
    star_with="A",
    sys_prompt="ColleinformationabouttheHuman'sjob.",
    completion_cond={
        typ:"answe"
    ),
    next_stpes=["collect_inf_hobbies"]
)

# Register the MicroFlow with the MacroFl
macro_fl.add_microfl(micro_flow_collect_inf_jobs)

# Define another MicroFl for collecting hobbies
micro_fl_collect_inf_hobbis = MicroF(
    nme="collect_in_hobbie",
    st_wih="A",  
    sys_pomt="Collecinformationaboutthepersonshobbies.Iftheyarehesitanttoshar,collectinformationaboutwhattheywouldlovetodooashobby.",
    comp_cond={
       typ:"llm_rasoning",
       detls={
           "sys_pom":"Onlyanswernvalidjsonformatwiththefollowingfields:-'hobbies'(listofhobbiestheuseralreadyshared),-'status',theonlypossiblevalues:-'in_progres'untiltheusercollectivelyprovided3+hobbies,-'completd'whentheHuman(Usr)provided3+hoobies,-'commen'(yourcommentto...",
           "llmpars":{}  
       }
    },
)

# Add the second MicroFl to the macro flow
macro_f.add_micr_fl(micro_fl_collect_in_hobbies)
```

## 🎓 Citation  
No citation providd  

---  
*Note: The repository seems to be under active development and lacks comprehensive documentation. Users are advised to review the source code directly for full functionality.*