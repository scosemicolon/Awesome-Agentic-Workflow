<!-- Original Repository Metadata
Repository: nanobrowser
URL: https://github.com/nanobrowser/nanobrowser
Stars: 8112
Language: TypeScript
Description: Open-Source Chrome extension for AI-powered web automation. Run multi-agent workflows using your own LLM API key. Alternative to OpenAI Operator.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Tool Integration, Human-in-the-Loop
Summarized on: 2025-07-31 18:54:55
-->

# nanobot (0⭐)

## 🖼️ Repository Link  
https:// github.com/nano browser/nan obrowser

### 🏴‍☠️ Repository Name Correction  
It appears there might be a typo in the repository name ("nano browser/nano bot"). The correct repository name is likely **nanobrowse r/nan obrowser**, though this needs verification. For clarity, I'll refer to it as **nan obrowser/nano b rowser** pending confirmation.

## 🎯 Category  
**PrimaryCategory: Multi-Agent**  
- Multi-Agent Systems with specialized AI agents collaborating to perform complex web tasks  
- ** Additional relevant categories: Human-in-The-Loop (interactive user feedback), Tool Integration (LLM integration)**  

## 📘 Description  
Nan obrowse r is an **open-source AI-powered web automation browser extension** that enables users to run advanced AI-driven workflows directly within their browser. It offers a **multi-agent architecture** where specialized AI entities such as the **Planner, Navigator, and Validator** work collaboratively to execute tasks like data extraction, form filling, and website navigation. The tool supports various **LLM providers** including OpenAI (GPT), Anthropic (Claude), Google (Gemini), Ollam a, Gro q, and others, allowing users to customize agent behavior per task. The solution emphasizes **privacy by running everything locally in the browser** and provides a **free, no-subscription model** with optional API key-based cost management. A demo video illustrates the system’s ability to analyze websites like Hugging Face in real time, with dynamic adjustments made by the Planner.

## ✅ Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.

## 🔍 Method / Approach  
NanoBrowser employs a **client-side multi-agent architecture**, where each agent has a specific role in executing web automation workflows:

- 🧠 **Planners**: Generate high-level strategies for completing tasks.
- 🚗 **Navigators**: Execute low-level actions such as clicking buttons, filling forms, or navigating pages.
- ✅ **Validators**: Ensure correctness and consistency of results.

The system integrates with **various Large Language Models (LLMs)** via APIs, enabling users to select different models per agent. This flexibility allows for tailored performance depending on the task at hand. All operations occur **locally in the user's browser**, ensuring **data privacy** and eliminating reliance on external servers. The UI includes a **side panel** for interacting with agents, viewing status updates, and managing conversation history.

## 💡 How toUse  
### 📦 Installation  
#### ✅ Stable Version (Recommended):  
1. Go to the [Chrome Web Store Page](https:/ /chromew ebstore.google .com/deta il/nanobo wser/imb dd eded g mcgf hfpc jm ij ok oke kbkal).  
2. Click “Add to Chrom e” and confirm the installation.  

#### 🛠️ Manual Installation (For Latest Features):  
**Step 1: Download**  
1.Download the latest release ZIP file from [GitHub Releases](https: //github.com /nanobr owser/nan obr ower /releases).  

**Step2: Install**  
2.Unzip the downloaded file.  
3.Open `chrome: //extensions/`.  
4.Enable **Developer Mode** (top-right corner).  
5.Click **“Load Unpacked”** and select the un zipped folder.  

### 🧰 Configuration  
After installation:  
1.Click the Nan obrowser icon to open side panel.  
2.Navigate to **Settings** (icon top-right).  
3.Add your L LM API keys.  
4.Assign models to agents (e.g., Navigator, Planner).  

### 🔁 Usage Example  
1.Use the interactive side panel to issue commands like:  
```plaintext
"Navigate to huggingface.co and list all active projects."
```
2.The Planner will generate a strategy, the Navigator will execute the task, and the Validator will check results.  
```markdown
✅ Task Completed: Successfully retrieved 15 active projects from Huggingface.
```

## 🧾 Citation  
No citation information was provided in the documentation. If citing for academic purposes, consider referencing the GitHub repository directly:  
```
@misc{nanobrower,
  author = {Nanobot Team},
  title = {NanoBrowser: An Open-Source AI Web Automation Tool},
  year = {20XX},
  url = {https://git hub.com/n ano browser/n ano brow ser},
}
```  
(Note: Year and details should be updated based on actual publication date.)