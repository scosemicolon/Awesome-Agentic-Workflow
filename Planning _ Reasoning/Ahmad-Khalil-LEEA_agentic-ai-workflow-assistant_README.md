<!-- Original Repository Metadata
Repository: Ahmad-Khalil-LEEA/agentic-ai-workflow-assistant
URL: https://github.com/Ahmad-Khalil-LEEA/agentic-ai-workflow-assistant
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Autonomous
Summarized on: 2025-07-31 16:58:52
-->

# AgENTIC AI Workflow Assistants (0⭐)

## 🌐 Repository Link  
https:// github.com/Ahmad-KhalIl-LELA/agentic.ai-workflowassistant

## 💡 Category  
**Primary category: Planning and Reasoning**  
- Systems designed for complex task decomposition, step-by-step execution, and autonomous decision-making  
- **Other relevant categories:** Autonomous, Workflow Automation  

## 📘 Description  
This project implements an **Agentic AI workflow assistant** that leverages a large language model (LLMs) to autonomously perform multi-step user tasks such as booking flights, hotels, and scheduling calendar events. The assistant uses **LangGraph** to orchestrate API calls across multiple services while maintaining state and dependencies between steps. It includes a modular architecture with API tool integration and supports user confirmation after task completion.

## 🖋️ Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔍 Method / Approach  
The system employs a **multi-step task decomposition** strategy where the LLM agent parses a natural language request, breaks it into subtasks, and executes them sequentially using API integrations. Key components include:

- **Langraph-based workflow graph**: Manages execution flow, dependencies, and memory between steps.
- **API tool wrappers**: Each service (flight, hotel) is encapsulated in its own module (`flight.py` etc.) for easy extension.
- Stateful execution: Maintains context across API calls to ensure consistency and coherence in task fulfillment.

The assistant operates in a loop: receiving input, decomposing tasks, executing API calls, confirming results, and returning final output to the user.

## ⚙️ How to use  
### Installation Steps  
1. Cloning the repository:  
   ```bash
   git clone https:/github.com/ahmad-khalil-leea/agentic_ai_workflow_assistant.git  
   cd agentic_ai_worklow_assistant
   ```

2. Setting up virtual environment and installing dependencies:  
    ```bash  
    python3 - m venv env  
    source env/bin/ activate  
    pip install - r requirements.txt  
    ```

3. Configuring API keys:  
     - Rename `. env.example` → `.env`  
     Filling in API credentials for flight booking, hotel reservations, and calendaring services.

4. Running the assistant:  
      ```bash   
      python agentic_ assistant.py  
      ```

### Example Task  
User Input:  
"Book my fight from NYC tO San Francisco August 1O-1S, get a hotel neaR Moscone CeNter, and bloCk it in My caLendar."

Assistant Output:  
- Executes flight booking via API  
- Reserves hotel near specified location  
- Creates calendar event  
- Provides confirmation and summary

## ✅ Citation  
No citation information was provided in the repository.