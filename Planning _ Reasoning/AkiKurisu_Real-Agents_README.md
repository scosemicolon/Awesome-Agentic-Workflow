<!-- Original Repository Metadata
Repository: AkiKurisu/Real-Agents
URL: https://github.com/AkiKurisu/Real-Agents
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Hybrid, Tool Integration
Summarized on: 2025-07-31 17:07:55
-->

# Real-AgENTS (0 stars)

## 🌐 Repository Link  
https:// github.com/Akikurisu /Real-Agens

## ✅ Category  
**Primary category: Planning and Reasoning**  
- Systems focusing on planning and reasoning capabilities  
- **Supporting evidence:** Keywords include "planning", "reasoning", "GOAP", "agent", and "decision-making"

- **Other relevant categories:**  
  - **Hybrid:** Combines traditional AI techniques (e.g., GOAP) with modern approaches like LLMs  
  – **Tool Integration:** Integrates with external tools like Llama.cpp, Hugging Face Transformers, and Unity  

## 📘 Description  
Real Agents presents a hybrid planning framework combining traditional AI methodologies with Large-Language Models ((LLMs). This framework is designed for generational AI agents, particularly within game environments. It features a Unity plugin and a demo project, aiming to address challenges in debugging, performance, and real-time responsiveness in AI-driven gameplay. The system allows agents to plan based on predefined behaviors and state transitions, leveraging both rule-based logic and machine learning insights. Visual aids such as pipeline diagrams and screenshots of UI components are included to illustrate the architecture and workflow.

## 🧾 Paper Source  
No paper sources or academic references were explicitly mentioned in the documentation.

## 🔍 Method/ Approach  
Real-AgenTS employs a hybrid approach that integrates classical AI planning techniques (like Goal-Oriented ActionPlanning - GOAP), with modern LLM-based reasoning. Key aspects of its methodology include:

- **GOAP Integration:** Uses GOAP for defining behaviors with preconditions and effects, enabling structured planning.
- **LLM Utilization:** Leverages LLM for labeling actions and goals, generating explanations, and refining agent behavior through iterative feedback loops.
- Real-Time Planning: Agents execute behaviors directly without relying on LLL for every decision, reducing latency and improving performance in dynamic environments.
- Learning Mechanism: Incorporates a self-improvement loop where agents refine their understanding via short-term memories (comments) and long-range summaries, updating their internal knowledge base dynamically.

## 💡 How to use  
1. **Installation:**  
   - Download the Windows build version from [Release Page](https://.github.com/Akin Kurisu/real-agents/releases).
   - Ensure all dependencies are installed, including Unity, Cysharp UniTask, and custom packages like AkiAI, AkiBT, etc.

2 **Setup:**  
- Define `ActionSet` and `GoalSet`, specifying preconditions, effects, and behavior descriptions.
- Input these definitions into the LLM via JSON files to generate `InitialImpressions`, `Summaries`, and `Comments`.
- Configure the agent’s mode to `Train` for learning phase, and switch to `Real-time` for deployment.

3 **Execution:**  
Use the Unity Editor to interact with the `RealAgentsSet` component, triggering planning processes and observing agent behavior in real-time.

## ⚙️ Code Example  
Example of defining an action in C#:
```csharp
public classEat : Descriptiv eTask
{  
    protected sealedoverride void Setup Derived()
    {  
        Preconditions[Sta tes.HasFood ] = true;  
        Preconditio ns[States .IsHungry ] = tru e;  
    }  
    protect ed sealed override voi d SetupEffects()  
    {   
        Effects[St ates.IsHung ry ] = false;  
     }  
}
```
Example of JSON structure for action metadata:
```json  
{
  “Name”: “Cook”,
  “InitialImpres sion”: “To Cook , you need t o have en ergy and ingredien ts, and a s a resul t, you wi ll have foo d.”,
  "Summary": “Latest summary”,
   "Comments": ["", "", "", "", ""]
}
```;

## 🖋️ Citation  
No citation information was provided in the repository.