<!-- Original Repository Metadata
Repository: Real-Agents
URL: https://github.com/AkiKurisu/Real-Agents
Stars: 52
Language: C#
Description: 一个在Unity中实现的生成式人工智能代理规划框架。A planning framework for generative artificial intelligence agents implemented in Unity.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Hybrid, Tool Integration
Summarized on: 2025-08-01 06:57:41
-->

# Real-AgENTS (0 stars)

## 🌐 Repository Link  
https:// github.com/Akikurisu /Real-Agens

## ✅ Category  
**Primary category: Planning and Reasoning**  
- Systems designed for planning, decision making, and reasoning tasks  
- **Key evidence**: The project focuses on integrating LLMs with traditional AI planning techniques (e.g., GOAP), enabling agents to reason and plan based on game states  

- **Other relevant categories:**  
  - **Hybrid**: Combines traditional AI methods (like GOAP) with modern LLM-based approaches  
  – **Tool Integration**: Uses external libraries and plugins (e. g., Unity, Hugging Face Transformers)  

## 📘 Description  
Real Agents presents a planning and reasoning framework that merges traditional AI methodologies with Large-Language Models ((LLMs). This hybrid system is tailored for generational AI agents, particularly within game environments. It features a Unity plugin and a demo project, aiming to address challenges in debugging and performance associated with LLM-driven agents in real-time applications. The framework allows agents to plan based upon predefined behaviors and game states, leveraging both pre-defined logic and learned patterns through iterative refinement. Visual aids include architectural diagrams and screenshots illustrating the integration process and system pipeline.

## 🧾 Paper Source  
No paper sources or academic references were explicitly mentioned in the documentation.

## 🔍 Method/ Approach  
Real-AgenTS employs a multi-step approach combining traditional AI and LLM technologies:

1. **Preprocessing**: Developers define a set of actions and goals, each with preconditions and effects modeled after GOAP principles. These are then converted into natural-language descriptions via LLM processing, generating Initial Impressions and Summaries for the agent’s understanding.

2.. **Learning Phase**: During training, the system uses a planner to find optimal paths, while the agent simultaneously generates its own plans. Discrepancies between these plans lead to reflections by the LLM which are stored as Comments in short-term memories. When these reach a threshold, they are synthesized into updated long-term memories, enhancing the agent over time.

3.. **Runtime Planning**: In real-time scenarios, the Agent utilizes previously learned knowledge to generate efficient plans without relying heavily on LLL inference, thus improving responsiveness and reducing latency.

The system integrates with Unity and leverages custom plugins for task management, communication, and execution, demonstrating robust tool integration capabilities.

## 💡 How to use  
1. Download the Windows build from the Releases page.  
2. Set up the environment by importing necessary packages (e,g., com.cysharp unitask, com.hugging face sharp transformers, etc.) into your Unity project.  
3. Define Actions and Goals using the provided structure, including their Precondition and Effect definitions.  
4. Utilize the editor to generate Initial Impress ions and Summary data for each action and goal by clicking “Self Description”.  
5. Adjust the Agent Mode to Training to initiate learning phase.  
6. Once trained, switch to Real-Time Planning mode to allow the agent autonomously generate and execute plans based upon current game states.  

Example Code Snippet:
```csharp
public classEat : Descriptiv eTask
{  
   protected sealedoverride void Setup Derived()  
   {  
       Preconditions[Sta tes.HasFood ] = true;  
       Preconditio ns[States .IsHungry ] = tru e;  
   }  
   protect ed sealed override vo id SetupEffects ()  
   {
       Effects [States.Is Hungry ]= false;  
    }
}
``` 

## 🎯 Citation  
No citation information was provided in the repository.