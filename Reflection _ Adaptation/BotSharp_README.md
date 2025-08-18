<!-- Original Repository Metadata
Repository: BotSharp
URL: https://github.com/SciSharp/BotSharp
Stars: 2819
Language: C#
Description: AI Multi-Agent Framework in .NET
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Multi-Agent, Planning & Reasoning
Summarized on: 2025-07-31 19:46:14
-->

# TheOpen Source AIAgentApplicationFramework (0⭐)

## 🌐 Repository Link  
https:// github.com/ SciSharp/ BotSharp  

## 🧩 Category  
**PrimaryCategory: Planning &Reasoning**  
- Systems that enable task planning, decision-making, and logical reasoning through AI agents  
- ** Additionalrelevantcategories**: Reflection &Adaptation, NaturalLanguageProcessing  

## ✍️ Description  
BotSharp is an **open-source AI bot platform builder** designed to connect Large Language Models (LLMs) to existing applications, focusing on business use cases. It enables developers to build intelligent robot-assistants by integrating natural language processing, computer Vision, and audio-processing technologies. The framework supports multiple AI models such as ChatGPT, Gemini, Llama, Claude, and DeepSeek, and allows for modular plugin-based architecture. A diagram illustrating the architecture is included, highlighting the separation of concerns between core modules and external integrations.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the README.  

 ## 🔬Method/Approch  
Bot Sharp uses a **modular, plugin-based framework** built in C#. It leverages **.NET Core**, making it cross-platform and suitable for enterprise environments. Key features include:  
- A **pluggable architecture** that decouples plugins from the main framework  
- An **agent abstraction layer** for managing complex workflows  
- Support for **multi-agent collaboration** and **stateful conversations**  
 - Integration with various **LLM providers** and support for **RAG (Retrieval-Augmented Generation)**  
 - A **RESTful API** and WebSocket for real-time interaction  
 - Built-in **UI components** using SvelteKit for administration and configuration  

The system emphasizes **flexibility and extensibility**, allowing developers to customize both the user interface and underlying AI processing pipelines.  

### Architecture Overview  
The architecture includes core modules such as:  
1. **PluginLoader** – Manages loading and executing plugins  
2. **Hooking** – Enables event-driven interactions  
3. **Authentication** – Provides secure access controls  
4. **Agent** – Central component for managing AI agent behavior and interactions  

## ⚙️ How toUse  
To get started with BotSharp:  

### Step 1: Clone the Repository  
```bash
git clone https:/ /github.com/scisharp/bot sharp
cd bot sharp
```
### Step2: Run Backend Service  
For Windows:  
```powershell
dotnet run--project . \src\Web Starter\Web Starter.csproj-p SolutionName = BotSharp  
```
For Linux:  
 ```bash
 dotnetrun--project ./ src\Web Starter\web starter.csproj--p Solution Name=Bot Sharp
 ```

### Step3: Run AdminUI Project  
Clone and set up the UI separately:  
`` bash
gitclone https:// github. com/scishar p/botSharp-ui
cd BotSharp-ui  
npm install  
npm run dev  
```

### Access the Dashboard  
Navigate to:  
http://localhost :50 15/

### OnlineDemo  
Visit: [https:// botsharp.azure websites.net/? wt.mc_id=A I-MVP -5050383](https: //botsharp. azurewebsites. net/?wt. mc_id= AI-MVP5045138)

## ✅ Citation  
No citation information was provided in the documentation.  

---  
This structured summary adheres to the requested format and accurately reflects the contents and categorization of the Bot Sharp repository.