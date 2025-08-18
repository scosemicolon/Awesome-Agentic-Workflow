<!-- Original Repository Metadata
Repository: kiki-ai-workflow
URL: https://github.com/ognistik/kiki-ai-workflow
Stars: 72
Language: JavaScript
Description: AI-Powered Chat & Text Tools for Alfred
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 04:58:18
-->

# kikki-ai_workflow (0⭐)

## 🌐 Repository Link  
https:// github.com/ogrnistik/kikiai-workflow  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
Kikiis anAIutilitythatallowsusers tointeractwithvariousLLMs such asOpenAIChatGPT,OpenRouter,Antropic, andcustomAPIendpoints. ItfeaturesquickchatsfromAlfred’scommandbar,presetconfigurationforpromptandmodelsettings,offlinecapabilities,Markdownchatintegration, andWhisperAItanscriptiontools. Theprojectincludesvisualslike screenshots andvideos to demonstrate its functionality.  

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
Kikibuilds uponAlfredworkflowsto enable seamless interaction withLLMs via command-line and GUI tools. It usesAPItokens for authentication and leverages`jq` for request formatting. Key components include:  
- **Alfred Workflow**: For triggering AI interactions via keyboard shortcuts and command bar.  
- API Integration: Supports multiple providers (OpenAI, Open Router, Anthropic) and custom endpoints.  
 - **Markdown Support**: Enables AI-driven text processing within markdown editors.  
  - **Offline Mode**: Allows interaction with locally hosted LLMs via custom API endpoints.  

The system emphasizes customization through presets, allowing users to define prompts, roles, and parameters for different tasks like translation, grammar checking, and idea generation.  

### 📌 Key Technical Elements  
- Uses `jq` to parse and format JSON responses from LLM APIs.  
   - Requires Homebrew for installation (`brew installjq`).  
- Integrates with macOS Alfred for quick access and automation.  
     - Utilizes Universal Actions for resuming chats from context files.  
      - Includes support for hotkeys and snippets for trigger-based execution.  

---

## 🛠️ How toUse  
### Installation & Setup  
1. Install Homebrew (if not already installed):  
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```
2. Install `jq`:  
``` bash
brew install j q
```
3. Clone the repository:  
``` shell
git clone https:// github .com /ognistik /kiki- ai-workflow.git
```

4. Configure API tokens:  
   Set up OpenAI,Open Router,Anthropic, or custom APIendpoint URLs in the Alfred workflow settings.  
5. Choose a default model and data directory for storing chat history.  

#### Usage Examples  
- Initiate a chat from Alfred'scommand bar:  
  Press the assigned shortcut to launch a new chat session.  
   
- Use presets for specific tasks:  
    - Grammar correction: `grammar fix`  
    -- Translation: `translate to Spanish`  
     -- Tone adjustment: `make it formal`  

- Markdown Chat:  
Open a markdown file in your editor, add a preset header (e.g., `# Chat Settings: model= gpt-3.5-turbo`), and execute AI queries directly from the document.  

- Offline Mode:  
Configure a local LLM server (e,g., Ollama) and point Kiki's API endpoint to it for offline operation.  

--- 

## 📘 Citation  
No citationprovided  

---  
**Note**: The repository appears to focus on tooling and workflow integration rather than novel AI research. Its primary value lies in enhancing productivity through streamlined AI interaction across various platforms.