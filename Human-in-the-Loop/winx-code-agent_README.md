<!-- Original Repository Metadata
Repository: winx-code-agent
URL: https://github.com/gabrielmaialva33/winx-code-agent
Stars: 5
Language: Rust
Description: ✨ A high-performance code agent written in Rust, combining the best features of WCGW for maximum efficiency and semantic capabilities. 🦀
Primary Category: Human-in-the-Loop
All Categories: Human-in-the-Loop, Planning & Reasoning
Summarized on: 2025-08-02 04:50:42
-->

#For development (⭐ 0)

## 🗂️ Repository Link  
https:// github.com/gabormaialvaa/winx_code_agent  

## 🧭 Category  
**Primary category: Human-In-The-Loop**  
- Systems that require human interaction and feedback during operation  
- **Other relevant categories:** Planning &Reasoning  

## ✍️ Description  
Winx Code Agent is a high-performance **Rust-based tool** designed to provide **shell execution**, **file management**, and **LLM integration** capabilities for code agent systems. It enables **human-in-the-loop workflows** where large language models (e.g., Claude) can interact with a real-world environment through the **Model Context Protocol** (MPC). The tool supports advanced file operations, command execution, and multiple operational modes tailored for different use cases like planning, editing, and restricted modification. It also includes media support and context-aware project management features.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔍 Method / Approach  
The project implements a **high-performance Rust framework** that provides the following capabilities:  
- Shell execution with **persistent sessions** and **PTY support**  
  - Enables full interactive shell experience  
- Advanced **file operations** including reading, writing, editing with **line-range support**, and smart caching  
- Integration with **LLMs via the MPC protocol** (Model ContextProtocol)  
  This allows seamless communication between the code agent and external models such as **Claude**  
The architecture emphasizes **performance, reliability, and flexibility**, supporting various modes of operation for different tasks (e. g., planning, coding, and analysis).

## ✅ How to use  
### 🧰 Prerequisites  
- Rust compiler version 1 .70+  
- Tok io runtime  

### 🛢️ Installation Steps  
1. Cloning the repository:  
   ```bash
   git clone https:/ /github.com/ gabriel maialva 33 /winx-code-agent .git && cd wix
   ```
2. Building the project:  
    ```bash  
    # Development build  
    cargo build  
   
    # Production build  
   cargo build -- release  
    ```
3. Running the agent:  
      ```bash   
      # Using cargo  
      cargo run  
   
      Or directly  
      ./target/release /win x-code-agent  
      ```

### 🔧 Integrating with Claude  
1.Configure Claude’s settings:  
  ```json  
  {  
    "m cpServers": {  
      "win x": {   
        "command":"/ path/to/win x-code-ag ent",  
        "args":[],  
        env":{  
          "R UST_LOG":"info"  
        }  
      }  
    }  
  }  
   ```
   Save this JSON in `claude _desktop_config.json` (typically located at `~/Library/ApplicationSupport/Claud e/cla ud e_desktop_ config.json` on macOS).
2. Restart Claude to apply changes.
3. Use the Win x tools through the Claude interface.

### 🕹️ Available Commands  
#### 🚪 Initialize  
Always call first to setup workspace:  
```json  
initialize(  
  type = "first_call",  
  any_work space_path = "/path /to /project",  
mode_name = "wcgw"  
)  
```

#### 🖨️ Bash Command  
Execute shell actions:  
Example:  
```
bash_command(  
action_json = {"command": “ls - la”},  
chat_id = "i1 23 4"  
)
```
Check status:  
`bash_command(action_json={“status_check”: true}, chat_id=”i1...”)`

Send input:  
 `bash_command({“send_text”: “y”}, “i1…”)`  
Send special keys:  
 ```json 
 bash_command({ "send_special s": [" Enter ", " CtrlC "] }, "i 1...")
 ```

#### 💾 File Operations  
- `read_files()` – Read files by path with optional line numbers  
-`file_write_ or_edit()` – Write or modify files with search-replace blocks  
- Example:  
 ```
 file_write_oredit(file_path="/ path /to/file.rs", percentage_to_ch ange=1 00, file_content..." , chat_id=...)
 ```

## 🎓 Citation  
No citation information was provided in the repository.