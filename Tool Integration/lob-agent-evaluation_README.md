<!-- Original Repository Metadata
Repository: lob-agent-evaluation
URL: https://github.com/marcgs/lob-agent-evaluation
Stars: 9
Language: Python
Description: Showcase of a line-of-business agent with evaluation framework
Primary Category: Tool Integration
All Categories: Tool Integration
Summarized on: 2025-08-01 22:27:09
-->

# Line_of_Business Agent Evaluation (⭐ 0)

## 🌐 Repository Link  
https:// github.com/marcs/lob_agent_evaluation

## 💡 Category  
**Primary category: Tool integration**  
- Projects integrating with external APIs, tools, or frameworks  
- Tools for building and evaluating AI-driven chatbots  

## 📘 Description  
This project provides a comprehensive implementation of a Line-of-business chatbot using Semantic Kernel, focused on support ticket management. It also includes an advanced evaluation framework for assessing the performance of large language model (LLM)-powered agents in enterprise environments. The framework integrates with Azure AI Evaluation and supports scalable testing through test-case generation and metric calculation.

## 🧪 Paper Source  
No paper sources or academic references were mentioned in the README or documentation.

## 🔍 Method / Approach  
The project employs a **Semantic Kernel**-based chatbot to manage support tickets, allowing users to create, update, and search tickets. The evaluation framework uses an **LLM-based user simulator**, a **test cases factory**, and the **Azure AI evaluation SDK** to measure performance across multiple dimensions. Key components include:

- **Semantic Plugins**: For interacting with backend systems via function calls.
- **Workflow Definitions**: To guide conversation flows.
- A **Ground Truth Dataset**: For benchmarking and validation.
- An **Evaluation Service**: That leverages Azure AI Foundries for tracking and comparison.

The system is designed to be extensible, making it suitable for migrating to other business applications.

## ✅ How toUse  
### Installation & Setup  
1. **Deploy an Azure OpenAI model** (e.g., GPT-3.5 or GPT4o).
2. **Configure environment variables** by creating a `.env file` from `.env_template`.
3. **Set up the development environment** using Visual Studio Codes Dev Containers extension or manually set up a Python virtual environment.

### Running the Application  
- Start the chat bot:  
  ```bash
  make chatbot
  ```
- Run evaluation tests:  
   ```bash  
   make chatbooteval
   ```

### Project Structure Overview  
- `apps/chatbot`: Contains the chat logic, plugins, and workflows.
- `evaluations`: Houses the evaluation service, test cases, and ground truth data.

## ⚙️ Citation  
No citation information was provided in the repository.