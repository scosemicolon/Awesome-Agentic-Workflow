<!-- Original Repository Metadata
Repository: micro-agent
URL: https://github.com/pHaeusler/micro-agent
Stars: 444
Language: Python
Description: A tiny implementation of an autonomous agent powered by LLMs (OpenAI GPT-4)
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-07-31 22:42:14
-->

# MicroAgent (0 stars)

## 🌐 Repository Link  
https:// github.com/pHaesusler/micr-agent

### 🧩 Category  
**Primary category: Planning and Reasoning**  
- Systems designed for planning, logical reasoning, decision-making processes  
- **Other relevant categories:** Autonomous  

## 📘 Description  
MicroAgent is a minimal implementation of a self-directed AI agent driven by large language models (LLMs), specifically OpenAI's GPT series. It functions as a rudimentary AI software developer capable of autonomously generating code based on a defined purpose. The project serves as both a research platform for exploring agent development and a stepping stone toward more advanced artificial general intelligence (AGI). The agent operates through a simple state machine framework where each state executes specific actions and transitions to subsequent states based on LLM-generated decisions. Visual aids such as flow charts and purpose diagrams are included to illustrate the agent’s operational structure and objectives.

## 🧾 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.

## 🔍 Method / Approach  
Micro Agent employs a lightweight state machine architecture where each "state" represents a distinct phase of execution. The primary state, `MAIN`, interacts with an LLM (e.g., GPT) to determine the next action or state transition. The agent maintains a `goal` (or `purpose`) and a dynamic `task`. It can update its task independently but cannot alter its overarching goal. Key functionalities include:

- Writing and modifying code files (`MODIFY-FILE`, `ADD-FILE`)
- Testing newly created functionality (`TEST`)
- Completing tasks (`COMPLETE`)
- Reflecting on progress and adjusting tasks (`SELF-REFLECT`)

The agent uses natural language processing to interpret and generate instructions, making it adaptable for various coding tasks. However, due to its simplicity, it faces challenges in handling complex applications like web services or REST APIs.

## ✅ How toUse  
To utilize MicroAgent:

1. **Set up API access**:  
   Set your ` OPENAI_API KEY` environment variables to enable interaction with the LGM model.

2. **Configure the purpose and directory**:  
    Edit the `run. py` file to define the agent's objective (`purpose`) as well as the target directory for the generated code.

3. **Run the agent**:  
     Execute the script using the command:  
     ```bash
     python run.py
     ```

4. **Observe the agent in action**:  
      The agent will autonomously perform tasks, including writing code, testing, and updating its task list based on feedback from the LMM.

5. **Visualize the workflow**:  
       Refer to the accompanying diagram (`flow_chart. png`) to understand the agent`s state transitions and overall behavior.

## ⚙️ Citation  
No citation details or academic attribution instructions were provided in the repository.