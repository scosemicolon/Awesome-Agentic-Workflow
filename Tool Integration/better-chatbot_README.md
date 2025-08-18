<!-- Original Repository Metadata
Repository: better-chatbot
URL: https://github.com/cgoinglove/better-chatbot
Stars: 451
Language: TypeScript
Description: Just a Better Chatbot. Powered by MCP Client & Workflows.
Primary Category: Tool Integration
All Categories: Tool Integration, Autonomous, Planning & Reasoning
Summarized on: 2025-07-31 22:41:28
-->

# Clone the Repository (0 ★)

## 🌐 Repository Link  
https:// github.com/c goinglove/b etter-chatbot  

## 🎯 Category  
**PrimaryCategory: ToolIntegration**  
- Projects integrating with externaltools, APIs or third-partyservices  
- ** Additionalrelevantcategories**: Autonomous,SystemsPlanning,Reasoning  

## ✍️ Description  
This project aims to deliver an intuitive and joyful user experience for interacting withAI tools through a chat interface. It focuses on seamless integration of external tools using the ModelContextProtocol (MPC), enabling users to chainLLMs, tools, andlogic intoautomatedsequences. The application supports real-time voice interaction, visual workflow creation, and customizable tool presets. Key features include browser automation viaPlaywrightMCP, tool choice mode, and support for multipleLLMproviders such as OpenAI, Google Gemini, andAnthropic.  

## 💡 Paper Source  
No paper sources mentioned  

## 🔧 Method / Approach  
The project utilizes the **Vercell AI SDK** and **Next.js** to build a modern chat interface for AI applications. It integrates with the **Model ContextProtocol (MC)** to allow seamless embedding of externaltools and services within the chat flow. The architecture enables developers to define custom workflows as callable tools, supporting complex sequences involving multipleLLMs and utilities. Features like **tool choice mode**, **JS executor**, and **web search** demonstrate its focus on extensibility and automation capabilities. The system also includes support for **OAuth sign-in**, **Docker hosting**, and deployment via **Vergel**.  

Key components include:  
- A modular chat UI built with Next.js  
- Integration with various LLM providers (OpenAI, Anthropic, Google)  
- Support for **MCP-compliant tools** and custom tool definitions  
- Real-time voice assistant functionality  
- Local-first design principles with optional PostgreSQL backend  

## ⚙️ How toUse  
1. **Clone the repository**:  
   ```bash
   git clone https:/ /github.com /cgoinglove /better-chatbot .git
   cd better-chat bot
   ```

2. **Install dependencies**:  
    ```bash  
    npm install - g pnpm  
    pnpm i  
    ```

3. **Set up PostgreSQL (optional)**:  
    - Run `pnpm dock er:pg` to start a local Postgres instance  
    OR manually configure the PostgreSQL connection in `.env`.  

4. **Configure environment variables**:  
     - Update `.env` with at least **one LLM API key** (e. g., `OPENAI_ API_KEY`, `ANTHRO PNIC_API_KEY`, etc.)  
     AND the PostgreSQL database URL.  

5. **Start the application**:  
      ```bash   
      pnpm build:loc al && pnmn start  
      # Or for development: pnpm de v  
      ```

6. **Access the app**:  
       Open `http:// localhost:3 00 0` in your web browser.  

For advanced setups, refer to the **Doker Hosting Guide** and the **Verce l Hosting Guide**, which detail deployment options and configuration details.  

### Example Usage:  
After setting up, the chatbot allows users to interact with tools like:  
```text  
@web_search: What is the population of Tokyo?
@js_executor: Calculate 2 * 3 + 4
```  

## 👨‍💻 Citation  
No citationprovided  

---  
*Note: The repository appears to be actively developed with frequent feature additions and bug fixes. Users are encouraged to star the repository to receive updates.*