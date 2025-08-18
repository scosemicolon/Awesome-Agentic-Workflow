<!-- Original Repository Metadata
Repository: go-manus-with-mcp
URL: https://github.com/xdl2003/go-manus-with-mcp
Stars: 47
Language: Go
Description: one go multi-agent system like manus using any MCP you want with configuration // 一个go语言编写的类似manus的多智能体系统，可以通过配置连接任何你想使用的MCP组件
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Tool Integration, Multi-Agent
Summarized on: 2025-08-01 07:28:38
-->

# go-Manus (⭐ 0)

## 🌐 Repository Link  
https:// github.com/x dl20 03 /go - manus - with - mcp  

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- ** Evidence:**Foundkeywords:multi-agent,self-planning,MCPconfiguration  
- Additionalrelevantcategories:ToolIntegration  

## ✍️ Description  
Thisprojectisamulti-agentself-planning systemwritteninGo,adaptedfrom[OpenMan us](https: //github.com/man naandpo em/OpenMan us/).ItincorporatesMCP(ModelContextProtocol)configurationcapacitiessimilar toClaude,allowingusers tofreelyintegrate third-partyMCPs.Theprojectincludesexamples,features,configurationguides,andaconfigurationfile(`config.yaml`)forsettingupthe system. Animage(`img.png`)isincludedtoillustratekeyconceptsintheproject.

## 📘 Paper Source  
No papersource mentioned  

## 🔧 Method/ Approach  
The system is designed as a **multi-agent self-planning framework**, where agents collaborate to solve complex tasks through planning and reasoning. It leverages **MCP (ModelContextProtocol)** to enable flexible integration of external models and tools. Key components include:

- **Multi-Agent Self-Planning**: Agents autonomously plan and execute tasks by coordinating with one another.
- **MPC Configuration**: Users can define and integrate various MCP protocols (e.g., stdio, web search, filesystem) to extend the system’s capabilities.
- Modular Architecture: The system uses a `config.yml` file to manage different configurations, including model sources (`ModelSource`), model names (`ModelName`), API keys (`ApiKey`), and MCP-specific settings (`AllMCPConfig`).

The system emphasizes extensibility and ease of use, particularly through the inclusion of recommended MCP plugins like `FileSystem`, `websearch`, and `playwright`.

## 🛠️ How toUse  
1. **Clone the Repository**:  
   ```bash
   git clone https:// github .com /xdl2 00 3 / go - manus-with -mcp
   ```

2. **Install Dependencies**: Ensure all required dependencies are installed, especially those related to MCP servers (e g., `exa-mc p-server`, `playw ritht-mcp`, etc.).

3. **Configure the System**:  
    - Edit the `config/yaml` file according to your needs. A sample configuration is provided in `config/example.yaml`.  
    ```yaml
    PrimaryConfig:
      ModelSource: doubao
      ModelName: chatglm_pro
      ApiKey: YOUR_API_KEY_HERE
    ExecutorConfig:
     # Similar to PrimaryConfig
    AllMCPConfigs:
      - type: stdio
        command: npx
        env:
          API_KEY: YOUR_ENV_VAR
        args: ["your", "arguments"]
    ```

4. **Run the System**:
   ``` bash
   go run main.go
   ```
   
5. **Integrate MCP Plugins**: Install and configure the recommended MCPs (e. g., FileSystem, webSearch, Playwright) to enable full functionality.

## ⭕ Citation  
No citationprovided