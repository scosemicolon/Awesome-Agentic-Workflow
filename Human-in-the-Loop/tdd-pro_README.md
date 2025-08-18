<!-- Original Repository Metadata
Repository: tdd-pro
URL: https://github.com/tdd-pro/tdd-pro
Stars: 12
Language: TypeScript
Description: TDD Workflow for Agentic Coding
Primary Category: Human-in-the-Loop
All Categories: Human-in-the-Loop, Planning & Reasoning
Summarized on: 2025-08-01 19:56:12
-->

# Tdd-Pro (1 ⭐)  

## �ink Repository Link  
https:// github.com/t dd-pro/t dd_pro  

## 🍵 Category  
**PrimaryCategory: Human-In-The-Loop**  
- Systemsrequiringhumanparticipationandfeedbackinthe decision-makingprocess  
- **Additionalsrelevantcategories**: Planning&Reasoning  

## ✍️ Description  
TDD-Pro is an AI-powered test-drivendevelopment (TDD) agent that integrates with Claude (Anthropic's large language model) to enable systematic, collaborative software development workflows. It provides an interactive terminal interface (TUI), supports feature management, AI-assisted planning, and integration-ready tools for developers. The tool emphasizes documentation, iterative testing, and real-time collaboration between humans and AI during the development lifecycle.  

The README includes ASCII art visuals that represent the tool’s interface and functionality, enhancing user experience with a clean, modern look.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the README or repository.  

 ## 🔬Method/Approch  
Tdd-Pro leverages **AI-powered planning** and a **Human-in-the-loop** framework to facilitate test-driven software development by integrating with Claude. Key components include:  

- **Interactive Terminal UI**: Built using Bubble Tea, providing syntax highlighting, smart completions, and multi-panel layouts for managing features and workflows.  
- AI-Assisted Planning: Uses prompts to gather requirements, generate test plans, and produce documentation.  
  - Supports **test-driven development**, **documentation generation**, and **technical design recommendations**.  
      - Integrates with **Claude API** for natural language processing and reasoning.  
        - Allows developers to configure their API keys via CLI or environment variables.  
          - Enables **real-time feature lifecycle tracking** (e.g., backlog → refinement).  
            - Offers **multi-feature support** for concurrent development.  
              - Includes **product requirement documents (PRDs)** and task breakdowns.  
                - Implements **ModelContextProtocol (MPC)** for compatibility with Claude Code and Cursor.  
                  - Provides **local-first** storage with a `.t dd-pro` folder structure.  
                    - Ensures **cross-platform compatibility** across macOS, Linux, and Windows (via wsl/wsl2).  

## ⚙️ How toUse  
### Installation Options  
1. One-line installation:  
   ```shell  
   curl -fs SL https:// raw.githubusercontent.com /t dd_pro/t dd pro/main/install|bash  
   ``  
2. Manual installation: Download from releases and extract:  
    ```shell   
    tar -xz f t dd pro-*. tar.gz  
    sudo mv td d pro /usr /local /bin/  
    chmod + x /usr/ local /bin /td d pro  
    ``  
3. Custom directory installation: Set `INSTALL_DIR` before running the installer.  
4. Development installation: Clone repo, install npm dependencies, and build from source.  

### Setup Steps  
1.
   ``` shell  
   cd your-project -directory  
   t dd-pro init  
   ```
2. Authenticate with Claude API:  
     ``` shell
     t dd -pro auth
     ```
   Or set `ANTHROPIC API KEY` as an environment variable.  

3. Launch the interactive terminal:  
      ``` shell   
      t dd_pro  
      ``  

### Key Commands  
- `t dd - pro -- help`: Show all commands.  
   - `t d d - pro init`: Initialize a new project.  
     - `td d -pro /features`: List all registered features.  
       - ` t dd _pro / quit`: Exit the interface.  

4. **Project Structure** after initialization:  
```
project-root/
├─ .t dd pro/
│  ├─ features/
├   ─ index.yml
│  └ features/
└   ┌── feature - name/
│      ├── index.yml
│      └ prd. md
│         └ tasks. yml
```  

## ❓Citation  
No citation information was provided in the repository. Developers should refer to the official documentation or contact the maintainers for attribution requirements if necessary.