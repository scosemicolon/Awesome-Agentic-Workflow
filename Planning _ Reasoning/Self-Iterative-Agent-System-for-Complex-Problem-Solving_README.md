<!-- Original Repository Metadata
Repository: Self-Iterative-Agent-System-for-Complex-Problem-Solving
URL: https://github.com/richards199999/Self-Iterative-Agent-System-for-Complex-Problem-Solving
Stars: 78
Language: nan
Description: Multiple instructed-LLMs engage in multi-round "self-questioning" to seek the optimal solution, borrowing from the idea of debate, iteratively refining the current problem-solving process, and finally selecting the optimal solution to give a conclusion.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-01 04:39:16
-->

# Self-Iterative AgentSystem for Complex Problemsolving (0 stars)

## 🖥️ Repository Link  
https:// github.com/richerds19899 /Self-Iterativ e-Agent- System-for-Compl ex-Probl em-Solving  

## 🧩 Category  
**Primary Cat egory: Planning&Reasoning**  
- Systems focu sed on plan ning, reas oning, an d logica l deci sion-ma king capab ilities  
- **Evi dence**: Found keyword s: proble m solv ing  
- Additional relev ant cat ego ries: Multi-Ag ent, Refl ection & Adapta tion  

## ✍️ Description  
The repo presents a self-iterative agent system designed for solving complex mathematical problems through iterative refinement using multiple large language models (LLMs). It employs a student-teacher framework where a main model generates solutions, while an evaluation model provides feedback for continuous improvement. The system includes a diagram illustrating the workflow, highlighting the interaction between models during the problem-solving and refinement phases.  

## 🔍 Paper Source  
No paper sourc e men tione d  

## 💡 Method/ Approach  
The system utilizes a multi-model architecture consisting of two pairs of models:
- **Main Model / Student Model**: Generates step-by-step solutions to mathematical problems.
- **Evaluation Model / Teacher Model**: Reviews the generated solutions, identifies potential errors, and provides feedback.

The process involves:
1. Main model solves the problem step-by step.
2. Evaluation model reviews the solution, checks for errors, evaluates logic, and summarizes feedback.
3. Feedback is sent back to the student model for revision.
4 This iteration repeats multiple times (e.g., 5 iterations).
5. Two separate model pairs are used to generate two refined answers.
5 Final comparison and selection of the best solution is done using GPT4 Turbo.

Key features include:
- Iterative refinement through self-questioning and feedback loops.
- Emphasis on logical rigor and clarity in problem-solving.
- Potential integration with RAG for knowledge retrieval and external tools.

## 🛠️ How toUse  
Unfortunately, no explicit installation instructions or usage examples are provided in the README. However, the system likely requires access to multiple LMs like GPT 4 Turbo, Claude 3 Op us, and possibly other models for evaluation and feedback. Users would need to:
1 Set up access to the required LLM APIs.
2 Implement the described workflow using custom scripts or frameworks.
3 Integrate feedback mechanisms between models.
4 Optionally incorporate RAG or external tools as suggested in the reflections.

## ✅ Citation  
No citation provid ed