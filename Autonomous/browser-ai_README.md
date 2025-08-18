<!-- Original Repository Metadata
Repository: browser-ai
URL: https://github.com/qckfx/browser-ai
Stars: 18
Language: TypeScript
Description: AI-powered MCP server that provides natural language control for browser automation. Built on Playwright with an intelligent sub-agent that handles tool orchestration, keeping browser automation details out of Claude's context window. Features OAuth authentication for Claude subscribers and seamless web task automation.
Primary Category: Autonomous
All Categories: Autonomous, Orchestrated
Summarized on: 2025-08-01 15:44:49
-->

# BrowserAI MCP Server (- ⭐)  

## 🔖 Repository Link  
https:// github.com/qcksfx/browser_ai  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Intelligent systems that operate independently without direct human intervention  
- ** Evidence**: Found keyword: "intelligent wrapper", "natural language interface", "automatically translates commands"  

## ✍️ Description  
Browser AI is an AI-powered Model Context Protocol (MCP) server designed to enable natural language control over browser automation through integration with Claude. It serves as an enhanced wrapper around Playwright's MCP server by leveraging Claude's capabilities to translate natural language instructions into executable Playwright commands. The system supports session management, error recovery, and intelligent tool mapping, making it suitable for complex browser automation workflows.  

## 💡 Paper Source  
No paper sources or academic references mentioned.  

 ## 🔬Method/Approaches  
The BrowserAI server employs a combination of natural language processing (NLP), AI-driven command interpretation, and browser automation technologies. Its core components include:  

- **AI Interpretation Layer**: Utilizes Claude's NLP capabilities to understand and break down natural language queries into actionable tasks.  
-**Playwright Integration**: Acts as a bridge between the AI layer and Playwright, translating interpreted commands into Playwrite tool calls.  
 - **OAuth & API Key Support**: Offers flexible authentication methods, including OAuth for Claude subscribers and API keys for Anthropic.  
  - **Session & Context Management**: Maintains state across multiple interactions to ensure continuity in automation tasks.  

The architecture follows a layered design where user input flows through Claude, which processes the request and generates Playwright-compatible commands executed via the MCP protocol.  

### Architecture Overview  
```
 User Command → Claudie → BrowserAI → Playright MCP → Browsers
```
The system also includes support for debugging, testing, and building from source, providing flexibility for both end-users and developers.  

 

## 🛠️ How toUse  
### Installation  
Install via Smithetry:  
```bash  
npx smithery cli install @qcfx/browserai --claudie  
```  
Or manually:  
 ```bash  
 npm install - g @qcfx/browserai  
 ```  
Or use npx:  
 ```
 npx @qc fx/browserai
 ```

### Setup  
#### Authentication  
Option 1 (OAuth):  
``` bash  
n px @q cf x/browserai - auth
```  
Option2 (API Key):  
Set env var:  
`` `
 export ANTHROPI C_API_KEY= "your_api_key_here"
```
#### Configuration with Claudie Code  
Add the server:  
` claude m cp add browser_ai -- n px --yes@qcf x/browser_ai@latest`  
For API key auth:  
 `claude mc p add browser_ ai --env ANT HROPIC API KEY="your_api_k ey_here" -- nxp --yes...`  

#### Alternative: Claude Desktop Config  
Update `cla ude_desktop_conf ig.json`:  
``` json  
{  
  "mc pServers": {  
    "br owser_ai": {   
      "com mand": "nxp",  
      "arg s": [" @q cfx/browser_ ai"],  
      ...
    }  
  }  
}  
```  

### Usage Examples  
- Navigate: "Go t o example.com an d wait for page to lo ad"  
- Click: "Click login button"  
 - Fill form: "Fill username field w ith 'j ohn.doe@email.com'"  
 - Take screenshot: "Take screenshot of current page"  
 

## ✅ Citation  
No citation information provided.  

---  
*Note: The repository appears to focus on practical application rather than theoretical research, emphasizing usability and integration with existing tools like Playwright and Claude.*