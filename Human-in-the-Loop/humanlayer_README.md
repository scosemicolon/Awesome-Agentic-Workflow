<!-- Original Repository Metadata
Repository: humanlayer
URL: https://github.com/humanlayer/humanlayer
Stars: 1015
Language: TypeScript
Description: HumanLayer enables AI agents to communicate with humans in tool-based and async workflows. Guarantee human oversight of high-stakes function calls with approval workflows across slack, email and more.  Bring your LLM and Framework of choice and start giving your AI agents safe access to the world. Agentic Workflows, human in the loop, tool calling
Primary Category: Human-in-the-Loop
All Categories: Human-in-the-Loop
Summarized on: 2025-07-31 20:59:30
-->

# made-up function, using whatever (⭐ 0)

## 🌐 Repository Link  
https:// github.com/hUMANLAYER/humanLayer

## 💡 Category  
**PrimaryCategory: Human-in-the-loop Agent System**  
- Systems that integrate human oversight, feedback loops, and collaborative decision-making within AI agent workflows  

## 📘 Description  
HumanLayer is an **API and SDK** that allows AI agents to interact with humans for assistance, feedback and approvals. It provides a bridge between large language models (LLMs) such as OpenAI, Claude and Llama and various frameworks like LangChain and CrewAI. The project emphasizes enabling AI agents with safe access and interaction with real-world systems by incorporating human input at critical points in their workflow. The documentation includes examples for both Python and TypeScript, along with video tutorials and integration guides. A diagram illustrating the tool calling loop is referenced, highlighting the importance of human involvement in agentic workflows.

## 🧾 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or documentation.

## 🔧 Method/Architecture  
Human Layer employs a **tool-based architecture** where AI agents can invoke predefined functions (tools) that require human intervention. These include features like `require_approval()` and `human_as_tool()`, which allow the agent to pause execution and request human input. The system integrates seamlessly with existing LLM frameworks and supports multiple programming languages (Python and TypeScript). The core mechanism involves defining tasks with prompts, specifying tools, and allowing the model to decide when to involve a human. This creates a hybrid system combining automated reasoning with human judgment.

## ✅ How toUse  
### Installation  
Install via pip for Python:  
```bash
pipinstall humanlayer  
```  
Install for TypeScript/JS:  
```
npx install @humantlayer/sdk  
```  

### Basic Usage (Python)  
```python  
from humanlayersdk import Humanlayer  
hl =Humanlayer()  

@hl.requirereapproval()  
def sendemail(to:str, subject:str, body:str):  
    """ Send an emailto the customer """  
    ...  

run_llmtask(  
    prompt="""
        Send anemail welcoming thecustomer to
        theplatform and encouragingthem to inviteateam member.
    """,  
    tools =[sendemail],  
    llmpath="gtp-40"  
)  
```

### Advanced Usage (Human as Tool)  
Use `human_astool()` to involve humans during task execution:  
 ```python  
contact_a_humans = hlhuman_astools()  

run_lmm_task(  
   prompt=""",
       Send anemial welcoming thecustomerto
       theplatformand encouraging themto inviteateammember.

       Contact a humanto collaborate andget feedbackon your emaildraft
   """,   
   tools=[ sendemail, contactahuman ],  
   llm = "gtp40"
)  
 ```

### Examples & Documentation  
Check out framework-specific examples in `./examples` or follow the [Quick Start Guide](https:/humanlayerdev/docs/ quickstart-python).

## 🖋️ Citation  
No citation information was provided in the documentation.