<!-- Original Repository Metadata
Repository: devlooper
URL: https://github.com/modal-labs/devlooper
Stars: 463
Language: Python
Description: A program synthesis agent that autonomously fixes its output by running tests!
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-07-31 22:32:57
-->

# 🥜 devloOPER (0⭐)

## 🌐 Repository Link  
https:// github.com/modal -labs/devloper

## 💡 Category  
**Primary category: Autonomous**  
- Systems that operate independently without human intervention  
- **Supporting evidence**: The project describes an autonomous program synthesis tool that iteratively fixes code through testing  

## 📘 Description  
`devlloper` is an autonomous code generation and refinement tool that synthesizes programs by iteratively running tests and modifying code until all test cases pass. It leverages a sandbox environment to isolate execution and progressively build upon a base configuration. The system supports multiple languages and frameworks, such as Python, Rust, and React, and demonstrates its capabilities through a video showing it generating a Python-based Voronoi diagram generator in 12 iterations.  

## 🔎 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.  

---

## 🔧 Method/ Approach  
`Devlooper`:  
- Extends the `smol-developer` framework by integrating with Modal's sandbox environment for isolated testing.  
- Uses a **debug loop** where the agent executes tests, analyzes errors via LLM diagnostics, and generates a `debug plan` to either modify files, install dependencies, or execute commands.  
  - Three types of debug actions: inspect & fix a code file, install a package, or run commands in an image.  
    - Additional actions can easily be added.  
      - The process mimics a chain-of-thought reasoning pattern, improving model accuracy.  
        - The system builds an environment template for each language/framework, allowing incremental construction of the runtime environment (like a Docker layer).  
          - Templates include support for Python, React + jest, and Rust.  
            - Users can contribute additional templates.  
              - The agent runs tests in isolation, using Modal’s sandbox to capture stdout/stderr for error diagnosis.  

--- 

## 🛠️ How to use  
### Setup  
1. Create a **Modal** account (contact akshat @ modal.com if on waitlist)  
2. **Install Modal CLI**:  
   ```bash
   pip install modal  
   ```
3. **Generate a Modal Token**:  
    ```bash  
    modal token new  
    ```
4. **Set up OpenAI API Key**:  
     - Create an OpenAI account and store your API key in a Modal Secret called `open_ai_secret`.  

### Execution  
Run the `modal-run` command from the root of the repo with a prompt and template:  
```bash  
modal run main.py --prompt "a simple web scraper" --templat "python"  
```  
Example prompts:  
- `"a simple graphics library"`  
- `'a todo list app'`  
- "a webscraping tool for checking restaurant reservations on Resny"  

Output is saved in the `output` folder unless otherwise specified with `--outpath`.  

---

### 🧾 Citation  
No citation information was provided in the repository.  

Let me know if you'd like help setting up or using this tool further!