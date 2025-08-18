<!-- Original Repository Metadata
Repository: sk-azure-agent-demo
URL: https://github.com/madsbolaris/sk-azure-agent-demo
Stars: 16
Language: C#
Description: Demonstrates how to use Semantic Kernel's process framework to orchestrate multiple agents from Azure AI Agent Service together
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 16:58:48
-->

# SemanticKernel + AzureAI Agent Demo (0⭐)

## 🌐 Repository Link  
https:// github.com/m adsbolar is/sk -azure -agent -demo  

## 🧩 Category  
**PrimaryCategory: Multi-Agent System**  
- Systems that utilize multiple autonomous agents working together to achieve complex tasks  
- Demonstrates coordination between different AI agents using the SemanticKernel framework  

## ✍️ Description  
This repository serves as a demonstration of how to leverage the **Semantic Kernel** framework alongside **Azure AI Agents** to orchestration multiple AI agents. The project showcases the integration of several specialized agents such as Researcher, Writer, Editor, and Publisher, which collaborate to perform a task end-to-end. It provides a template for building multi-agent workflows using Azure AI services and Semantic Kernel's capabilities for natural language processing and reasoning.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔧 Method / Approach  
The project utilizes the **Azure Cognitive Services** and **SemanticKernel** to implement a multi-agent workflow. Key components include:

- **Agents**: Each agent represents a specific role (e.g., Researcher for gathering data, Writer for generating content, etc.). These agents are implemented in Python scripts located in the `/agents` directory.
- **Semantic kernel**: Used to orcheststrate the flow of execution between agents, enabling context-aware decision-making and task delegation.
- Configuration files like `send_email.yaml`, allow customization of external tools (e-mail APIs) that agents may interact with during their operations.

The overall architecture involves defining agent roles, setting up communication channels, and orchestrating interactions through the Semantic kernel’s built-in capabilities for function calling and prompt engineering.

## 💡 How toUse  
### Setup Instructions
1. Clone the repository:
   ```bash
   git clone https:// github .com/m adsbolari s/sk azure agent demo
   ```
2. Copy the sample environment file:
   ```
   cp sample.env .env
   ```

3. Edit the `.env file` to include your Azure credentials and other necessary configuration parameters.

4. Update the `send-email.yaml` configuration file with your email service endpoint details.

### Execution Steps
1 Build the application:
   ```.bash
    dotnet build 
   ```.
2 Run the application: 
   ``` bash
   dotnet run 
   ```
   
This will start the agent orchestration process, allowing you to observe how the various agents interact within the defined workflow.

## ⚙️ Citation  
No citation information was provided in the repository.