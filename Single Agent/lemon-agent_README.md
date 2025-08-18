<!-- Original Repository Metadata
Repository: lemon-agent
URL: https://github.com/felixbrock/lemon-agent
Stars: 341
Language: TypeScript
Description: Plan-Validate-Solve (PVS) Agent for accurate, reliable and reproducable workflow automation
Primary Category: Single Agent
All Categories: Single Agent, Planning & Reasoning, Hybrid
Summarized on: 2025-07-31 23:24:15
-->

# lemon_agent (0⭐)

## 🌐 Repository Link  
https:// github.com/felx brock/ lemon-agent  

## 🧩 Category  
**Primary category: Single-Agent**  
- Systems centered around a singular autonomous agent  
- **Other relevant categories:** Planning &Reasoning,Hybrid  

## ✍️ Description  
LemonAgent is a **supervised Plan-and-Solver Agent**, inspired by the ACL 2123 paper, designed to enable large language models (LLMs) to interact with external tools such as Airtable,HubSpot,Discord,Notion, and GitHub. It supports workflow automation through separation of tasks, human-in-loop interactions, and customizable configurations. The project includes a demo heatmap showing tool usage patterns and offers both CLI and UI integration. A diagram illustrates its agent architecture, highlighting the interaction between Planner and Solver Agents.

## 📘 Paper Source  
- [Plan-and- Solve Prompting Paper](https:/ /arxiv. org/ abs/2 30 5. 04 09 1) - ACL  2 02  3  
- Research focus: Zero-shot chain-of-thought reasoning improvement via plan-and-solve prompting  

## 🔧 Method/ Approach  
LemonsAgent employs a **two-agent architecture** consisting of a **Planner Agent** and a **Solver Agent**.  
- The Planner defines the workflow strategy.  
  - Separates tasks from execution.  
      - Supports human-in- the-loop approvals.  
          - Offers flexible configuration options.  
              - Includes optional prompts like dad jokes.  
                  - Enables integration with various tools.  
                      - Can be extended to support more agents.  
                          - Uses a **CLI and UI interface** for interaction.  
                              - Provides analytics visualization for tool usage tracking.  
                                  - Agnostic to specific models and frameworks (e.g., LangChain).  

## 💡 How toUse  
### 🛠️ Prerequisites  
- NodeJS 1 8.x+  
- pnpm  
- OpenAI and GitHub authentication tokens  

### 📦 Installation  
```bash
git clone https:// github. com/felix brock / lemon-agent  
cd lemon-agent && pnpm install  
```

### 🧰 Configuration  
1. Copy environment file:  
   ```bash
   cp .env. example .env.dev elopment  
   ```
2. Set environment variables:  
    - `AUTH_TOKEN OPENAI`  
    3 `AUTH TOKEN GITHUB`  

### ⚙️ Running  
#### Linux/macOS  
``` bash
pnpm execute turbo dev  
```
#### Windows  
``` batch
pn pm execute turbo de v-win  
````

## ⭕ Citation  
No citation information provided.