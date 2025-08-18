<!-- Original Repository Metadata
Repository: rabbit
URL: https://github.com/wchisasa/rabbit
Stars: 17
Language: Python
Description: An fully autonomous agent that accesses the browser and performs tasks. 
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 16:19:01
-->

# 🦌 Rabbit (1 ⭐)  

## 🔖 Repository Link  
https://www.github.com/wchsisa/rabbit  

## 🎯 Category  
**Primary category: Autonomous**  
- **Fully autonomous systems** capable of executing complex web-based tasks without human intervention  
- Found keywords include: *autonomous*, *browser-controlling*, *LLMs*, *planning*, *memory*  
- Additional relevant categories: **Planning & Reasonning**

## 📘 Description  
Rabbit is a **modular, browser-controlled autonomous agent** framework that leverages Large Language Models (LLMs) and custom tooling to perform intelligent, multi-step web-based workflows. It supports tasks like research, information retrieval, and automated browser interactions through a flexible SDK and extensible architecture. The project includes demo videos, example workflows, and a well-structured directory layout for easy customization and extension.  

## ✅ Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.  

---

## 🔍 Method/ Approach  
The framework employs a **loop-based agent architecture**, where an autonomous agent continuously executes tasks by interacting with a **headless browser** via tools like Playwright or Puppeteer. Key components include:  

- **LLM Integration**: Uses models like Google Gemini for natural language processing and decision-making.  
- Memory Management: Maintains state and context through a `memory_manager.py` component.  
  - Enables long-term reasoning and task continuity.  
-
- **Task Planning**: Utilizes a `planner.py` module to break down complex workflows into manageable subtasks.  
  
The system is built around a **core SDK** (`rabbit-sdk/`) which provides modular components for extending functionality, including:  
- Browser controllers  
- Utility tools  
- Configuration loaders  
- Testing frameworks  

This design allows for seamless integration with external APIs, custom tools and third-party services.  

---  

## 💡 How to use  
### 📥 Installation  
1. **Clone the repository**  
   ```bash
   git clone https:/github.com/chisasa-rabbit.git  
   cd rabbit  
   ```

2. **Install dependencies**  
    ```bash  
    pip install - r requirements.txt  
    ```

3. **Set up environment variables**  
     Create a `. env` file at the root level with your LLM API key:  
     ```ini  
     GEMINI API KEY = your_gemini api_key_here  
     ```

### 🧾 Running Examples  
#### Simple Sentiment Task  
```bash  
cd examples  
python3 simples_browser_task . py  
```  
- Opens URLs related to AI and Safety  
- Scrapes content  
- Runs sentiment analysis  
- Outputs summarized results  

#### Complex Workflow  
``` bash  
python complex_workflow . py   
```  
Runs a comprehensive crypto analysis workflow, including scraping, sentiment analysis, and generating trading insights.  

### 🛰️ Testing  
Run unit tests with:  
``` python  
python test _ agent.py  
```  

---

### 🤖 Development  
For further development, explore the `rabbit_sdk` folder which contains all core modules. You can extend the toolset, integrate new LLM providers, or add features like persistent memory storage or a web interface.  

---
## 🖋️ Citation  
No citation information was provided in the repository.  

--  
**Note:** This summary has been generated based on the provided README content and repository structure. For more detailed documentation or additional resources, please refer to the official repository.