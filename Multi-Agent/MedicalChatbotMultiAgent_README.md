<!-- Original Repository Metadata
Repository: MedicalChatbotMultiAgent
URL: https://github.com/LiuQL2/MedicalChatbotMultiAgent
Stars: 9
Language: Python
Description: Multi-agent dialogue system for automatic diagnosis
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous, Reflection & Adaptation
Summarized on: 2025-08-01 22:19:13
-->

# Medical Chatbot Multi-Agent (0 stars)

## 🌐 Repository Link  
https:// github.com/LIUQL2 /MedicalChatbotMultiagent

## ✅ Category  
**Primary category: Multi-Agents**  
- Multi-Agent Systems with multiple autonomous agents collaborating to achieve a common goal  
- ** Evidence:** Found keywords such as "multi-agents" and "each agent is a specific policy"  
- Additional relevant categories: Autonomous, Reinforcement Learning, Task-Oriented Dialogue  

## 📘 Description  
This repository contains the implementation of a **task-oriented dialogue** system designed for **automatic medical diagnosis**. It employs **hierarchical reinforcement learning**, where the **low-level RL** involves **multiple agents**, each representing a specific disease-related policy. These agents operate independently and are selected by a **high-level RL agent** to interact with patients during each dialogue turn. The system is currently under development.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the README.

## 🔍 Method/ Approach  
The system uses **hierarchal reinforcement learning (HRL)** to structure its dialogue policy into two levels:  
- *Low-Level RL*: Implements **multi-agent systems**, where each agent corresponds to a specific type of medical condition. Each agent operates autonomously and follows a policy tailored to its domain.  
- High-Level RL: Acts as a coordinator that selects which low-level agent should handle the current dialogue turn based on the context and user input. This selection process ensures the system adapts dynamically to different diagnostic scenarios.  

The overall architecture combines **reinforcement learning techniques** with **multi-agent collaboration**, aiming to improve the accuracy and efficiency of automated medical diagnosis through dialogue interaction.

## 💡 How to use  
Currently, no detailed installation or usage instructions are provided in the repository. The README indicates that the project is still under development, so further documentation may not yet be complete. Users are encouraged to review the full codebase and contribute to ongoing development efforts.

## ⚙️ Citation  
No citation information or BibTeX entry was provided in this repository.