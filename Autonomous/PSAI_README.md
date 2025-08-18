<!-- Original Repository Metadata
Repository: PSAI
URL: https://github.com/dfinke/PSAI
Stars: 213
Language: PowerShell
Description: PowerShell AI module. Think ChatGPT meets PowerShell - Includes Autonomous Agents
Primary Category: Autonomous
All Categories: Autonomous, Human-in-the-Loop, Planning & Reasoning
Summarized on: 2025-08-01 00:36:10
-->

# PSAII (0 stars)

## 📘 Repository Link  
https:// github.com/ dfinke/ PSAI  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems that operate independently without human intervention  
- **Other relevant categories:** Human-in-The-Loop (allows for user interaction), Planning &Reasoning (enables task execution through logical processes)  

## 💡 Description  
PSAI is a PowerShell module that integrates AI capabilities, specifically leveraging OpenAI models, into PowerShell scripts and command-line workflows. The project enables users to create autonomous agents that perform various tasks such as file searches and data analysis. It provides a bridge between traditional scripting environments and modern AI technologies, offering a flexible interface for interacting with AI models via PowerShell. The README includes an image titled "PSAI.jpg," which likely serves as branding or logo representation.  

## ✅ Paper Source  
No paper sources or academic references were mentioned in the documentation.  

 ## 🧠 Method / Approach  
PSAII utilizes OpenAI APIs (both standard and Azure-based) to provide AI-powered functionality within PowerShell. It introduces the concept of **autonomous agents**, which are customizable tools that can execute complex operations like web searches or data processing. These agents are built using PowerShell cmdlets and functions that interact with OpenAI’s models. The architecture supports multiple configurations, including direct API access and Azure Open AI integration, allowing flexibility in deployment and usage scenarios.  

The core method involves setting up an environment with an API key, configuring the necessary parameters, and then invoking AI-powered functions through PowerShell commands. For instance, the `Invoke-OIAChat` function sends prompts to AI models and returns responses, enabling script authors to embed intelligent behavior into their workflows.  

### Key Technical Components:
- **API Integration:** Direct connection to OpenAI or Azure OpenAi endpoints.
- **Agent-Based Architecture:** Enables creation of specialized AI agents for specific tasks.
- PowerShell Scripting Interface: Seamless integration with existing PowerShell workflows.  
- Configuration Management: Support for both standard and enterprise-grade (Azure) setups.  

---

## 🛠️ How to use  
### Installation  
Install the module using PowerShell:  
```powershll
Install-module -Name PSGAI
```
Ensure you have PowerShell 7+ installed for compatibility.  

#### Setup Steps  
1. Obtain an **OpenAI** API key or **Azure Open AI** credentials.  
2. Set the required environment variables or secrets:  
   ```powershell  
   $env:OPENAIKEY = "your_openai_api_key"
   ```
   or for Azure Open Ai:
   ``` powershell
   $secrets  = @{
       apiURI        = "<Azure API URI>";
       apiKey        = "<<Azure API Key>>";
       apiVersion    = "<API version>";
       deploymentName= "<Deployment name>";
       organizationId= "<optional org id>";
   }
   Set-OAIprovider AzureOpenAi
   Set-AzOAI Secrets @secrets
   ```

#### Usage Examples  
- Start a conversation with AI:  
  ```powersh
  Start-Conversation
  ```
- Execute a prompt:  
    ```powershel
    Invoke-OAIchat 'How to output files in PowerShell? '
    ```

---

## ⚙️ Citation  
No citation information was provided in the repository.  

---