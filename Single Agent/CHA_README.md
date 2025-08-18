<!-- Original Repository Metadata
Repository: CHA
URL: https://github.com/Institute4FutureHealth/CHA
Stars: 99
Language: Python
Description: Conversational Health Agents: A Personalized LLM-powered Agent Framework
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 03:20:34
-->

# Create a virtual Environment (0⭐)

## 🌐 Repository Link  
https:// github.com/ Institute4 FutureHealth/ CHA  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
CHA is an AI framework that enables the creation and execution of complex workflows involving a single intelligent agent. It provides tools for integrating various AI models, such as OpenAI's GPT series, along with external APIs like Serper and PlayWright for web automation. The framework includes a user-friendly interface accessible via a local server, allowing users to interact with the AI agent through a browser. A screenshot of the interface is included in the documentation, highlighting its usability and design.  

## 🔎 Paper Source  
No paper sourcementioned  

## 💡 Method/ Approach  
CHA employs a modular architecture centered around a **single-agent paradigm**, where the AI operates as a unified decision-making unit. Key components include:  
- Integration with large language models (LLMs) like GPT-3.  
- Support for task execution via external APIs (e.g., Serp API for search).  
- Web automation capabilities using Playwright.  
The system allows users to define and execute workflows by combining these components into a cohesive process. The interface simplifies interaction with the agent, making it accessible for both developers and end-users.  

### Technical Highlights:  
1. **Modular Design**: Components are decoupled, enabling easy customization and extension.  
2. **API Integration**: Supports multiple third-party services for enhanced functionality.  
3. **Web Interface**: Provides a GUI for interacting with the single agent without coding.  
4. **Virtual Environment Setup**: Ensures isolation and reproducibility of the development environment.  

---

## 🛠️ How toUse  
### Installation  
#### Option 1: Using pip  
```bash  
pip installopenCHA  
playwrightinstall  
```  

#### Option2: ManualInstallation  
``` bash  
gitclonehttps:// gitHub.com/ Institute4 Future Health/ CHAgit  
cdCHA  
pipinstall-e'.[all]'  
playwriteinstall  
```

#### Option3: Minimum Requirements  
```  
pipinstalle'.[minimum]'  
``` 

### Configuration  
Set required API keys as environment variables:  
``` shell  
exportOPENAI_API KEY="your_api_key"  
exportSERPAPI APIKEY="your_search_api_key”  
```   

### Execution  
Run the framework with:  
 ``` python  
 fromopenCHAimportopenCHA   
 cha=openCHA()  
 cha.run_withinterface()  
 ```  

Access the interface at:  
**http:/ /12.7. 0. 1 :78 60**  

### Examples  
Visit the [examples page]( https:// docs.opencha .com /examples /index.html ) for detailed use cases and sample workflows.  

---  

## ⚙️ Citation  
No citationprovided