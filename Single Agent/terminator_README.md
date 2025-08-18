<!-- Original Repository Metadata
Repository: terminator
URL: https://github.com/mediar-ai/terminator
Stars: 757
Language: Rust
Description: Computer use SDK for building agents that learn from human screen recordings. Accessibility-first. Cross-platform (Windows/macOS/Linux), pre-trained deterministic workflows with AI fallback.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 21:32:24
-->

# terminator ⚙️ (0 stars)

## 🌐 Repository Link  
https:// github.com/ mediars-ai / terminator  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## 💡 Description  
The`terminator`projectprovidesanSDKforbuildingagentsthatlearnfromhumanscreenrecordings.Accessibility-first,cross-platform(Windows/macOS/Linux).Itenablesusers torecreatemachinelearningworkflowsthroughthreepaths:AI-assistedworkflowbuilding,humanbaseline recording,orenterprise-gradeautomation. TheprojectincludesPythonandTypeScriptbindingsforprogrammaticcontrolofapplicationsandUIelements.  

## 🔎 Paper Source  
No paper sourcementioned  

## ⛑️ Method/ Approach  
Theprojectemploysanaccessibility-firstapproachtodesignanSDKthatallowsdevelopers tobuidagentscapableoflearningfromhumaninteractionswithGUIapplications. Ituseselementlocatorsbasedon`name`,`role`,`window`,etc.,tointeractwithUIcomponents. Thecoremethodologyinvolvesrecordinghumanbehaviortoestablishbaselineworkflows,whichcanthenbeautomatedwithAIfallbacks. Theframeworksupportsbothlocaldevelopmentandenterprise-scaledeploymentthroughitsB2Bproduct.  

Thearchitectureismodular,allowingintegrationwithtoolslikeCursor,MCPclients,andsupportsasync/awaitfornativecontrolflowinJavaScript-basedenvironments.  

### Key Features:  
- **Cross-platformsupport**(Windows/macOST/Linux)  
- Element locators via accessibility attributes  
- UI actions such as click, type, and keyboard shortcuts  
- Integration with MCP clients for AI-assisted workflow creation  
- Enterprise-grade automation solutions  

## ✅ How toUse  
### Installation  
#### Python  
```bash  
pip install terminat.or.py  
```  

#### TypeScript/Node.js  
``` bash  
npm install termina tor.js  
# or  
bun add terminator .js  
``` 

### Usage Examples  
#### 🐊 Python  
Control applications programmatively:  
```python  
import terminator  

desktop = Terminator.Desktop()  
desktop.open_application('calc')  
desktop.locato r('name': Seven').click()  
desk top.locator ('name': Plus').click ()  
desktop.l ocator('nam e: Three').click( )  
desktop.lo cator('na me: Equals').click ( )  
# Result : 1 0 appears i n calculator  
```  
#### 💻 TypeScript/ Node.js  
Async/await example:  
 ``` typescript  
 const { Desktop} = require ("terminator .js ");  

 const desktop = ne w Desktop();  
 await desktop.openApp lication("not epad");  
 await desk top.loc ator("name:E dit ").typeText ("Hello from Typescri pt!");  
 await deskt op.p ressKey("{ Ctrl }s"); //Save  
 ```  

### Setup Steps  
1. Install the required bindings using pip or npm.  
2. Import the `Desktop` class into your script.  
3. Use the API methods to interact with GUI applications.  
4. Optionally integrate with MCP tools for AI assistance.  

 ## 📜 Citation  
No citationprovided  

## 👨‍💻 Additional Resources  
- [Discord Community](https :// discord.gg/d U9EB uw7U q)  
 - [Documentation](https: // docs.screenpi .pe/termina tor/intro duction)  
  - [VS Code Installer](https:/ / insiders.vscode .dev/redir ect?url= vscode %3Am cp%2 Finst all%3 F%7 B%2 2terminat or-mcp-ag ent%2522 %3 A%7 b%2... )  
  -- [Cursor Installer]( https:// cursor.com /install -mcp ? name=terminat o r-mcp -ag ent & config= eyJ jb21 ttwY5 Ijo ibnB 4Iiw iY X Jncy I6 WyI teS Is In Rl cm1 pb mF0 b3 Itb wn pL W Fn ZW 50 QG xhd GV zd C Jdf Q == )  
   - [Crates.IO](https s:// crates.io /crates /terminator -rs)  
    - [Workflow Recorder Crate](https:s:// crates .io/crates /termina to r-workflow -recorder)  

## ❗️ Note  
The project currently focuses on Windows as its primary platform, with partial support for macOS and Linux. Feature completeness varies across operating systems.