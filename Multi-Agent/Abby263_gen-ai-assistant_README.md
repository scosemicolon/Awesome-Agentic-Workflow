<!-- Original Repository Metadata
Repository: Abby263/gen-ai-assistant
URL: https://github.com/Abby263/gen-ai-assistant
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-07-31 16:20:12
-->

# Omni-Assist: An All-in-one AI Personal Agent (0 stars)

## 🌐 Repository Link  
https:// github.com/abby262/gen- ai-assistant  

## 🎯 Category  
**Primary category: Multi-agent System**  
- Hierarchical multi-agent architecture with supervisor and sub-agENTS  
- Integration of various AI functionalities across communication platforms  

## ✍️ Description  
Omni-Assist is an advanced AI personal assistant designed to manage multiple aspects of daily life, such as email handling, calendar scheduling, to-dos, Slack interaction, and web-based research. It operates through a hierarchical multi-agent framework where a central Supervisor Agent coordinates with specialized subagents for specific tasks. The system supports integration with Telegram, Slack or WhatsApp for user interaction. A notable feature includes the RAGE agent which enables querying of a personalized knowledge base containing documents, images, and spreadsheets. The project includes a detailed flowchart illustrating its architecture.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the README.

## 🔧 Method / Approach  
Omnil Assist employs a **multi-agent system**, specifically a **Hierarchical Multi-Agent Architecture**, where the **Supervisor Agent** acts as the central coordinator managing interactions with **six specialized subagencies**:

1️⃣ **EmailAgent**: Handles email-related operations.
2️⃝ **CalendarAgent**: Manages calendar events.
3️₊ **NotionsAgent**: Interacts with Notions for to-do management.
4️⁄ **SlacksAgent**: Engages with Slack for message handling.
5️⒌ **ResearchAgent**: Conducts web research and scrapes information.
6️❼ **RAGEAgent**: Retrieves and generates responses using a knowledge base.

The system utilizes **LangChain** and **Langgraph** for constructing AI agents, along with **LLMs** such as GPT-3, LLaMA 3 and Gemini. It also integrates with **Google API** for accessing services like Gmail, Calendar and Contacts, while using a **NotION client** for interfacing with NotION.

## ✅ How to use  
To set up and utilize Omni-Assit, follow these steps:

### Setup Environment
```bash
mkdir -p ./data/{documents/images/spreadsheets} 
```

### Add Files
Place your documents, image, and spreadsheet files into the corresponding directories within `./data`.

### Query Knowledge Base
Use your preferred messaging platform (Telegram, Slacks, or WhattsApp) to ask questions about your knowledge database. Examples include:
- `"What are key findings from the Q3 report?"`
- `"Show me project timelines from the docs"`

### Technical Requirements
Ensure dependencies are installed, including:
- LangChain
- LangGraph
- Google APIs
- Notion Client

## ⚙️ Citation  
No citation information was provided in the repository.