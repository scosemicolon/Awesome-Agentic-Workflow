<!-- Original Repository Metadata
Repository: agent-file
URL: https://github.com/letta-ai/agent-file
Stars: 882
Language: Python
Description: Agent File (.af): An open file format for serializing stateful AI agents with persistent memory and behavior. Share, checkpoint, and version control agents across compatible frameworks.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-07-31 21:20:32
-->

# Assuming an Letta server is running (0 stars)

## 🌐 Repository Link  
https:// github.com/ letta - ai / agent - file  

## 🧩 Category  
**Primary category: Planning and Reasoning**  
- Systems focusing on planning capabilities, reasoning mechanisms, and logic-based decision making  
- Includes agents with memory, task execution, and structured workflows  

## ✅ Description  
The `agent-file` repository introduces **Agent File (`*.af`**) as an open-standard file format designed to serialize **stateful artificial intelligence agents**. This format allows for the packaging of essential components such as system prompts (instructions), memory structures, tool configurations, and large language model (LLM) settings into a single portable file. The goal is to enable seamless sharing and interoperability across different AI frameworks, along with efficient version control and checkpointing of agent states.  

The repository includes downloadable example agents showcasing various functionalities like memory management, research workflows, customer service automation, and integration with external tools. It also provides guidance on using `.af files` with the Letta platform through its API, REST endpoints, and developer SDKs.  

## 🔎 Paper Source  
No paper sources or academic references were explicitly mentioned in the documentation.  

---

## 💡 Method/Architecture  
The **AgentFile** format is built around the concept of **serializing stateful AI agent configurations**, which include:  
- **System Prompts**: Instructional text guiding agent behavior.  
- Memory Structures: Persistent data storage for agent personality, user interactions, and contextual information.  
  - Supports both **infinite context** (e.g., MemGPT) and **stateless workflows**.  
 - Tool Configurations: Integration with external services and APIs (e,g., Tavily, Firecrawl, ComposIO).  
 - LLM Settings: Configuration parameters for large language models used by the agent.

This modular design ensures flexibility and portability, enabling agents to be shared across platforms without losing their functional integrity.  

---  

## 💻 How to use  
### Installation & Setup  
While no explicit installation instructions are provided, the repository assumes familiarity with the **Letta framework** and its ecosystem. Users should have access to either:  
1. **Letty Server** (via Docker, desktop app, or cloud deployment)  
2. **Developer SDKs** (Python or TypeScript)  
3. **ADE (Agent Development Environment)** for GUI-based agent creation  

### Usage Steps  
1️⃣ **Download Example Agents**  
   - Visit the [example list](#download-example_agents) and click on the `. af` file links to download pre-configured agents.  

2️₣ **Upload to Letta Platform**  
Use the Letty platform (server, desktop, or web interface) to import the `.affile` via:  
   ```bash
   curl -XPOST "http:/localhost: 82 83 /v1/ agents /import" - F "file = / path / to / agent / file.af"
   ```

3️⃝ **Run via Developer SDKs (Python/TypeScript)**  
Leverage the official Letta SDKs to programmatically import/export agents. For instance, in Node.js:  
```ts
// Example TypeScript snippet (not fully implemented in the README)
const response = await fetch('http://local host:8 28 3 / v1 / agents / import', {
  method: 'POST',
  body: new FormData(),
});
```

4️⁴ **Explore ADE Interface**  
Import `.af file` directly into the **Agent Development Enviornment (ADE)** for interactive agent configuration and testing.  

### Example Command (cURL)  
```bash
curl --form "file=@/path/to/file.af" http://localho st:8823/v 1/ agen ts / import
```

---

## 📘 Citation  
No citation information or BibTeX entry was provided in the repository.  

For further details, refer to the official [Letty documentation](https:/ docs.let ta.com/).