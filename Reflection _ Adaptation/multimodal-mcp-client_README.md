<!-- Original Repository Metadata
Repository: multimodal-mcp-client
URL: https://github.com/Ejb503/multimodal-mcp-client
Stars: 203
Language: TypeScript
Description: A Multi-modal MCP client for voice powered agentic workflows
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation
Summarized on: 2025-08-01 00:46:07
-->

# Systemrompt Multimodality MCP Client Project (0⭐)

## ❓ Repository Link  
https:// github.com/E jb50 3/m ultimodal -m cp -client  

## 🧩 Category  
**Primary Cate gory: AI Interaction & Voice Control**  
- Systems enabling natural language and multimod al intera ction with AI models  
- Tools for voice-controlled workflow orchestration using Model Control Protocol (MCP)  

## ✍️ Description  
This project provides a modern, voice-controlled interface for interacting with AI via Google Gemini (multimodal) and Anthro pic MCP (Mod el Cont rol Protoc ol). The client allows users to leverage natural speech input and multim odal processing to execute complex AI tasks. It supports both Systemprompt-provided MCP servers and custom configurations, offering flexibility for developers building voice-driven AI applications.  

## 🔍 Paper Source  
No paper sourc e mentioned  

## 💡 Method / Approach  
The project uses a combination of technologies including:  
- **Vite**, **React**, and **TypeScript** for a modern frontend stack  
- The **Web Speech API** for natural voice input  
- Integration with **Google Gemini** for multimodal processing  
- Implementation of the **Model Control Protocol (MPC)** for executing AI workflows  
- Custom configuration files (`mcp.conf ig.c ustom .json`) for connecting to MCP servers  

The architecture focuses on providing a seamless user experience through voice-first design while supporting extensible AI workflows via MCP. It includes features like real-time voice synthesis, state management, and hot module replacement for efficient development.  

Key components include:  
1. Voice recognition and command execution  
2. Multimodel input processing (text, voice)  
3. Integration with external AI models via MCP  
4. Configurable connection to custom or Systemprompt-based MCP servers  
5. Type-safe development with TypeScript  

## ⚙️ How to U se  
### Prerequisit es  
- Node.j s 1 6.x o r higher  
- npm v7.x o or higher  
-. A modern brow ser with Web Speec h API support  

### Setup Steps  
1.Clone the repo:  
```bash
git clone https ://github.com /E jb5 03 /multimoda l -m c p -cl ient .git
cd mult imodal -mc p -cli ent
```
2.Install dependencie s:  
```
npm install
cd proxy
npm install  
```

3.Configure the app:  
Navigate to the `conf ig` directory:  
`cd config`  
Copy example config to create a custom one:  
cp mcp.conf igure.example.json mc p.config.cus tom.json  

Add required API keys to the `.env `file (refer to `. env.exam ple` for guidance):  
- Google AI Studio (Gemini API key)  
- Systemprompt.io console (API key)  

### Usage Examples  
- Use voice commands to trigger AI workflows (e.g., "Run analysis on this image")  
- Configure custom MCP servers via `m cp.config.cu stom .jso n`  
- Access documentation at [https://sy stemprompt.io/d ocumentation](https ://systemprompt.i o/documentat ion)  

Note: The project is in early acces s and not yet compatib le with Safari.  

### Key Commands  
- `npm run dev`: Start development server  
-`npm run build`: Build production version  
- Run tests: `npm test`  

## 👥 Citation  
No citation provid ed