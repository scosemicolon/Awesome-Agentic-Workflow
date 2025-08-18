<!-- Original Repository Metadata
Repository: visual-ui-debug-agent-mcp
URL: https://github.com/samihalawa/visual-ui-debug-agent-mcp
Stars: 12
Language: JavaScript
Description: VUDA is an autonomous debugging agent that empowers AI models to visually analyze, test, and debug web
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 19:47:10
-->

# Vuda: Visual Ui Debug Agent  (0 stars)

## 🌐 Repository Link  
https://www.github.com/samuhalawa/Visual-ui-debug-Agent-MCP

## ✅ Category  
**Primary category: Autonomous**  
- Systems that operate independently without human input  
- **Key evidence**: The project explicitly describes itself as an "autonomous debugging agent"

## 📘 Description  
VUDA (Visual UI Debug Assistant) is an **autonomous AI-powered debugging agent** that allows AI models (including those lacking built-in visual capabilities) perform **visual analysis**, **UI testing**, and **debugging** of **web interfaces** using **Playwright**. It provides tools for automated testing of user workflows and validation of application performance, all without requiring human intervention. The tool includes features like visual comparison, console log monitoring, and performance metric analysis. A screenshot of the UI automation interface is included in the documentation.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the README or other files.

## 🔍 Method / Approach  
Vuda leverages **Playright** for browser automation and **MCP (Model Communication Protocol)** for communication with AI models. It operates as a **server-based agent** providing various tools for:

- Comprehensive **visual page analysis**
- **UI bug detection** through element inspection
- Automated **workflow testing** using predefined interaction sequences
- Validation of **API endpoints** with backend response verification
- Visual **comparison between different UI states**
- Monitoring of **console logs** and **performance metrics**

It emphasizes **efficiency** by reusing sessions and minimizing resource use, while generating detailed **reports** with **screenshots** and recommendations.

## 💡 How to use  
### Installation Options  

#### ① MCP Gateway  
Install via any MCP-compliant gateway:  
```bash  
# Example using Claude gateway  
claudegateway install visual-uidebug-agent-macp  
```

> Note: The actual command may vary depending on the specific MCP implementation.

#### ⓶ Quick Installation  
Run the one-liner script:  
```
curl -o - https://gist.githubusercontent.com/yourusername/yourgistid/raw | bash  
```:  
```shell  
curl -L https://git.io/JJzZk | bash # Replace with actual link  
```.

#### ➂ NPM  
Install globally via npm:  
 ```bash  
npm install --global visual-ui_debug_agent_mcp  
vuda # or visual-ui-deug-agent  
 ```

#### 🐳 Docker  
Pull and run the Docker image:  
 ```
 docker pull luigii1223/visual-uideug-agent:lates  
 docker run -d -p8090:9091 luigiii1213/visua...  
 ```. 

#### 🧱 Smithery Compatibility  
Use the provided configuration file for integration with Smitherry:  
 ``  
 smithery install vuda  
 npm run smitherry:key YOUR_API_KEY  
 ``  

#### 📦 Cross-platform support  
Install platform-specific packages:  
- macOS: `npm install visual_ui_debug_agent_darwin_x64`  
- Linux: `npminstall visual_ui_dbg_agent_linux_x65`  
etc.

### Usage Examples  
#### ❶ Enhanced Page Analyzer  
```js  
const analysisResult = await mcpcalltool('enhancedpageanalyzer', {  
  url:"https://exmaple.com/dashboard",  
  includeconsole: true,  
  mapelements: true  
});  
```.  

#### ❘ UI Workflow Validator  
```ts  
const workflowResult = awai mcpcalle('ui_workflowvalidator', {   
  starturl: 'https://eample.com/login',  
  taskdescription: 'User login',  
steps: [  
  {action:'fill', selector:'#username', value:'test'},  
  ...  
],  
capturescreenshots: 'all'  
});   
```. 

### Additional Resources  
See the [SMITHERYGUIDE.MD](./smitherly-guide.md) for more details on Smithery integration.

## ⚙️ Citation  
No citation information was provided in the repository.