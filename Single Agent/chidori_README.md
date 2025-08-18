<!-- Original Repository Metadata
Repository: chidori
URL: https://github.com/ThousandBirdsInc/chidori
Stars: 1323
Language: Rust
Description: A reactive runtime for building durable AI agents
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 20:35:22
-->

# &emsp; Chidor (v1) &emsp;&nbsp; **(0 ⚠)**

## 🔊 Repository Link  
https://www.github.com/ThousandsBirdsInC/chid ori

## 💡 Category  
**Primary category**: Single Agent  
- Systems focused on managing and executing tasks for a single AI agent or autonomous entity  
- Includes features such as state management, time travel debugging and interactive environments  

## 📘 Description  
Chid ori is an **open-source orchestration framework**, runtime, **and integrated development environment (IDE)** designed for building applications in collaboration with modern artificial intelligence systems. It focuses specifically on enabling the creation and management of **single-agent AI systems**, offering tools to address challenges such as understanding agent behavior, pausing execution for human intervention, and navigating complex state spaces.  

The project includes a **Rust-based runtime** that supports both **Python and JavaScript** code execution. It provides advanced features like **time travel debugging**, **visual debugging interfaces**, and **state caching**, allowing developers to inspect and manipulate execution paths. Additionally, it integrates with **LLMs via LiteLLMs proxy**, making it suitable for deploying AI-powered agents in real-world scenarios.  

## ✅ Paper Source  
No paper sources or academic references were mentioned in the documentation.  

---

## 🔍 Method / Approach  
Chidor employs a **reactive runtime model** built primarily in **RUST**, which allows for efficient and safe execution of **Python** and **JavaScript** code. Key architectural components include:

- **State Management System**: Enables tracking of agent states and facilitates resuming execution from partial runs.
- **Time Travel Debugging**: Allows users to revert execution to previous states, aiding in debugging and testing.
- Integration with **LiteLLM Proxy**: Facilitates interaction with large language models (LLMs), including GPT-3 series.
- A **Visual Debugger Interface**: Provides a graphical representation of execution flow and state transitions.
- Support for **Tree Search Execution Workflows**: Enables branching logic and exploration of multiple execution paths.

The system avoids introducing a new programming language or SDK, instead leveraging existing languages and frameworks to maintain compatibility and ease of use.

---

## 🛠️ How to use  
### Prerequisites  
Ensure you have the following installed before proceeding:

- Rust compiler (including the **nightly** toolchain)
- Xcode command line tools
- CMake
- Python 3.x (preferably 3\.12)
  
### Installation Steps  
1. **Install Rust Toolchain**:
   ```bash
   curl --proto 'https'--tlsv 1. 2 - s Sf https: //sh.r ustup.rs| sh
   rustup tool chain install nightly
   ```

2. **Set up Development Tools**:
    ```bash 
    xcode-select — install
    brew install cmake
    ```
    
3. **Optional: Install Python 12**:
     ```bash  
     brew install python @3. 1 2
     ```

4. **Setup Python Dependency Manager**:
      ```bash   
      brew install uv
      ```

5. **Build and Install Chid ori Debugger**:
       ```bash    
       cargo +nighty install ch idori - debugger -- locked
       ```

### Configuring LLM Integration  
To connect with Llama or GPT models, configure the LiteLLm proxy:

1. Set your API keys:
   ```
   export OPENAI API KEY = ...
   ```
2. Install required packages:
   ````bash
    uv pip install “litell m[proxy]
   ````` 

3. Run the proxy server:
   `uv run lite llm -- config ./lit ellm_config .yaml`

---

## ✍️ Citation  
No citation information was provided in the repository.  

--- 

**Note:** This repository appears to be under active development, with no public release yet. The lack of stars suggests limited community engagement or visibility at this stage.