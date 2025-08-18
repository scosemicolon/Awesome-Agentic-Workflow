<!-- Original Repository Metadata
Repository: Andyinater/AutoGen_EnhancedAgents
URL: https://github.com/Andyinater/AutoGen_EnhancedAgents
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-07-31 17:54:55
-->

# Auto Gen_EnhacedAgents (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/ Andyinat er/Auto Gen_ EnhancedAgents  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Systems with self-contained decision-making capabilities  
- Designed for independent operation without external intervention  
- Incorporates memory management and autonomous behavior  

## ✍️ Description  
This repository contains **enhanced agents** built for Microsoft's AutoGenFramework. It introduces the **MemoryEnabled Agent (ME A)**, which provides persistent, autonomous memory management, enabling agents to store, retrieve, and summarize conversations dynamically. The implementation draws inspiration from human memory models, including Working Memory, Short-T erm Memory, and Long-T ermMemory. The repository includes a diagram illustrating the memory flow between these components.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the README.  

 ## 🧠 Method / Approach  
The **Memory Enabled Agent** enhances the standard AutoGen AssistantAgent by introducing a layered memory system:  

1. **Working Memory (Chat Context - CC):**  
   - Stores recent conversation messages.  
   – When the message count exceeds a threshold, a compression ration (CR₁) determines which messages are retained and which are moved to Short-Ter m Memory (ST M).  

2. **Short-TermMemory (STM):** Summary of recent interactions.  
    - When STM exceeds its limit, another compression ratio(CR₂) determines how many memories are moved into Long-Ter mmemory (L TM).  

3. **Long-Term Memor y (L T M):** Final storage for significant interactions. No explicit size limits are enforced, though the MMA is expected to manage it efficiently.  

The **Internal Memory ManagerAgent (M MA)** handles memory shifting, summarizing, and retrieval. It receives input from the MEA and performs actions like `append_t o_short_term_memo ry` or retrieves data from L TM based on user hints.  

Key technical aspects include:  
- Dynamic memory compression and summarization  
- Integration with AutoGen’s existing framework  
- Modular design allowing for plug-and-play functionality  

## ⚙️ How toUse  
To use this project, follow these steps:  

### Prerequisites  
Ensure you have Python installed along with the necessary dependencies for AutoGen. You may need to install AutoGen via pip:  
```bash
pip install autogen
```  

### Getting Started  
1. Clone the repository:  
   ```bash
   git clone https:// github .com/ Andyi nate r/Aut oGe n_E nhance dAge nts
   cd AutoGen_EnhancedAgents  
   ```

2. Explore the `MemoryEnabledAg ent` class and its associated methods.  

3.Run example scripts or modify the `MEA_Get tingStarted` section to test the agent’s memory functionalities.  

### Example Usage  
```python  
from auto_gen_enhanced_agents import MemoryEnabledAg ent  

agent = MemoryEnabledAgen t()  
agent.start_conversation()  
```  

For detailed execution control, refer to the `Controlling Execu tion` section in the documentation.  

Note: Specific usage details depend on the full implementation of the `ME A` class, which is not fully visible in the provided README. Further exploration of the codebase is recommended.  

---

## 📘 Citation  
No citation information or academic attribution instructions were provided in the repository.