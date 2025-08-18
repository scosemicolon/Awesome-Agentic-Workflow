<!-- Original Repository Metadata
Repository: Andyinater/AutoGen_MemoryManager
URL: https://github.com/Andyinater/AutoGen_MemoryManager
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 17:55:49
-->

# Autogen_MemoryMemoryManager (⭐ 0)

## 🌐 Repository Link  
https:// github.com/andyinater/auto-gen-memorymanager

## ✅ Category  
**Primary category: Single-Agent System**  
- Systems focused on a single AI agent with specialized functionality  
- Memory management within an AutoGEn-based agent framework  

## 📘 Description  
AutoGen_MemorManager is a prototype implementation demonstrating how a long-term memory file integration can be achieved within an [AutoGen](https://microsoft.github.io/autogen/) agent system. The project explores a method for automating memory updates and retrieval during conversations, enabling the agent to maintain context across interactions. The system uses a plain-text memory file with pipe (`|`) delimiters to store user-related facts and preferences. Two agents—ConversingAgent & MemoryManager—are designed to collaborate: one handles dialogue, while the other manages memory updates. The solution aims to provide a foundation for more complex memory-driven applications.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔍 Method / Approach  
The system employs a **two-agent architecture** within the AutoGEnc framework:

1. **ConversatingAgent (CAA)**:  
   - Engages in natural language conversation with users.
   - Uses two functions to manage memory:
     - `write-to-memory-intent`: Triggers memory update when significant information is detected.
     - 'read-from-memory-inten': Retrieves memory at the beginning of a session or when recalling information.

2. **MemoryManagerAgent**:  
   Handles memory rewriting by:
   - Reading the current memory state.
   – Incorporating new data from the ConversatingAgent.
   — Rewriting the full memory file based on the updated information.

3. **UserProxy** and **UserProx_forFunctions**:  
    Serve as intermediaries for function calls between agents and human users.

The memory file acts as a persistent storage mechanism, allowing the agent system to retain contextual knowledge over multiple interactions.

## 💡 How to use  
To run the project, follow these steps:

1️⃣ **Installation Requirements**  
Ensure Python 3.x is installed. Install dependencies via pip:
```bash
pip install autogen
```

2️⁣ **Setup Instructions**  
Place a memory file named `memory.txt` in the root directory. The file should contain entries separated by `|`, e.g.:
```
User dislikes cilantro| User prefers sushi| ...
```

3️₣ **Running the Demo**  
Use the provided script or integrate the agents into your own AutoGen workflow. The Conversating Agent initiates the interaction, and memory updates occur automatically based on predefined rules.

4️⒌ **Example Usage**  
Start the conversation with:
```python
from autogen import ConversingAssistant, MemoryManagerAssistant
ca = ConversingAssitant(...)
mma = MemoryManagerAssitant(...) 
ca.start_conversation(mma)
```

## 🖋️ Citation  
No citation information was provided in the repository.