<!-- Original Repository Metadata
Repository: voice-mcp-agent
URL: https://github.com/den-vasyliev/voice-mcp-agent
Stars: 55
Language: Python
Description: A voice assistant application built with the LiveKit Agents framework, capable of using Model Context Protocol (MCP) tools to interact with external services
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 06:36:12
-->

# VoiceOPS: SRe & KubernetesAgent with MCP / A2ATools and Skills(0 ⚠️)

## 🌐 Repository Link  
https:// github.com/d en-vas yliev/vo ice-mcp-ag ent

## ✅ Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## 📘 Description  
VoiceOPS is a conversationalAI agent andvoiceassistantapplicationbuiltwiththeLiveKitAgentsframework,designedforSREandKubernetesoperations. It enables voice-basedinteractionsthroughspeech-to-text, natural languagereprocessing, and text-to-speakcapabilities. The agent integrates withModelContextProtocol(MCP)toolsfrommultipleexternalserverstoexecutecommandslike resource management, scaling, and logging within Kubernetes clusters. The project includes a schema diagram, terminal interface visuals, and a YouTube demo link for demonstration purposes.

## 🧾 Paper Source  
No paper sourcementioned  

## 🔍 Method / Approach  
The system leverages the Livekit Agents framework to build a single-agent architecture capable of interacting with external MCP servers through HTTP/SSESSE protocols. Key components include:

- Speech recognition using OpenAI Whisper
- NLP with OpenAI GTP-4O
- Text synthesis via ElevenL abs
- Voice Activity Detection (VAD) with Silero
- Support for flexible MCP server configurations (YAML-based)
- Integration capabilities with tools like `kubectl- ai` via Sup ergateway for stdin-based MCP services

The agent is designed to perform destructive actions on Kubernetes clusters, requiring caution when deployed in production environments. It emphasizes safety by advising users to test in isolated environments before deploying to live systems.

## 💡 How toUse  
### Installation & Setup  
1. Create and activate Python virtual env:  
   ```bash
   $ make v env
   ```

2. Install dependencies:  
    ```bash  
    $ make uv (optional)  
    ```

3. Set environment variables for API keys:  
     ```bash   
     $ export OPENAPI_KEY=...  
     $export ELEVENT_API_KEY = ...  
     ```

4. Configure MCP servers in `mcpservers.yaml`.  

### Running the Agent  
```bash  
$ make test  
$make run  
```

### Example MCP Server Setup  
For a sample Kubernetes MCP server:  
``` bash  
$ ALLOW_ONLY_NONDESTRUCTIVETOOLS=true PORT= 8 09 2 n px mcp -server -kubernetes  
```
Or for `kubectl -ai`:  
```  
$ npx - y supergateway--stdio "kubectl -ai -- llm -provider = openai -- model = gpt -4. 1 -- mcp server"  
``

Add the server URL to `m cp_servers.yaml`. 

### Usage Examples  
- Show resources in namespace:  
  >show me allresources in defaultnamespace  

- Scale deployment:  
>scale deployment my -app to  3replicas in dev  

## ⚙️ Citation  
No citationprovided