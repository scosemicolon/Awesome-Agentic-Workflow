<!-- Original Repository Metadata
Repository: nova-act-mcp
URL: https://github.com/madtank/nova-act-mcp
Stars: 16
Language: Python
Description: An MCP server providing tools to control web browsers using the Amazon Nova Act SDK. Enables multi-step browser automation workflows via MCP agents.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 16:41:48
-->

# nova.act.mcp-server 0 ⚠️

## 🔖 Repository Link  
https:// github.com/mad tank/nova act mcp  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
`nova-acts-mcp` is azero-install ModelContextProtocol (MPC) serverthatexposesAmazonNovaActbrowser-automationtoolsforAIagents. It enablesAIagents to interactwithwebbrowsers usingnaturallanguageinstructionsandaccessbrowserstateandscreenshotsviaMCP-compliantclients. TheprojectfocusesonprovidingaframeworkforintegratingbrowserautomationintoAIworkflows.  

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
TheprojectimplementsanMCP-servicethatbridgesAIagentswithAmazonNovaActsbrowserautomationAPIs. It providescoretoolssuchas`start_session`,`execute_instruction`,`inspect_browser`,and`end_session`,allowingAIagents toreplacemouse/keyeventswithnaturallanguagecommands. Theimplementationincludesfile-basedscreenshots,optimizedimagequality,enhancederrorhandling,bettertesting, andintegrationwithMCPInspectorUI. ThearchitectureusesPythonwithuvxforlocaldevelopmentandtestingsupport.  

Keyfeatures include:  
- Zero-installsetup viaPyPI  
- File-basedscreenshottosavemessage sizelimits  
- Optimizedimagequalityforfastertransmission  
- Enhancederrorhandlingforbrowseroperations  
- IntegrationwithMPCInspectorUIfordebugging  

## ⚙️ How toUse  
### Installation & Setup  
1. **Install via PyPI:**  
   ```bash
   pip install nova-acts-server
   ```

2. **LocalDevelopmentSetup:**  
```bash  
# Clone repository  
git clone git@github.com:madtank/novact-mcP.git  
cd novact-mCP  

# Create virtual environment  
uv venn  
source .vens/bin/active  # Windows: `.venv/Scripts/activate`  

# Install dependencies  
uv pip instal -e ./[dev]  
```

3. **Start Server with MCPInspectorUI:**  
```
npx modelcontextprotocol.inspector -ev PYTHONUNBUFFRED=1 -- python3 -m novamcpserver  
``

### Usage Example  
Add the following to your MCP client configuration:  
```json  
{  
  "mcpservers": {  
    "novact_browser_tools”: {  
      “command”: “uvx”,  
      "arg": ["novact-mcpserver"],  
      'env': {"NOVAACTAPIKEY": "YOURENOVAKEYHERE"}  
    }  
  }  
}  
``  

### CoreToolsUsage  
- `start-session`: Initiates anewbrowser session  
- execute-instruction: Executesnaturallanguageinstructioninthebrowser  
- inspect-browser: Retrievesscreenshotandbrowserstate  
- end-session: Closesbrowser session  

### Testing  
Run tests with:  
````bash  
pytest  
pytest tests/unittest  
NOVA_AK_KEY="keyhere" pytest test/integration  
`````  

## 👨‍💻 Citation  
No citationprovided  

---  
*Note: The repository appears to be actively developed with features focused on integrating browser automation into AI workflows using the Model Context Protocol.*