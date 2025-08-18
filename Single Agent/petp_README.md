<!-- Original Repository Metadata
Repository: petp
URL: https://github.com/lorisunjunbin/petp
Stars: 6
Language: Python
Description: RPA toolkit automating DevOps workflows. Orchestrate multi-tasks (SSH/AI/databases/web) via configurable pipelines with cron/loop support. All-in-one automation engine, GUI app support Windows and MacOS.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-02 02:07:51
-->

# ![ image ](./image/ petp_small .png) PET - P (0 stars)

## 🌐 Repository Link  
https:// github.com/ loris un jun bin / petp  

## 🧩 Category  
**Primary category:** Automation Tool  
- Tools that streamline repetitive tasks through scripting, configuration, or rule-based logic  
**All relevant categories:**  
- Automation Toolchain  
- RPA (Robotic Process Automation)  
- DevOps Tooling  
- Scripting Framework  

## ✍️ Description  
PET-P is a **techno-person RAP (Robots for People)** toolkit, serving as a **configurable task runner** and **execution engine** built using Python. It is designed to be user-friendly for **DevOps professionals**, **automation testers**, and developers looking to automate workflows.  

The framework supports **pipeline execution**, where multiple **executions** can be orchestrated into a **pipeline**, and each **execution** consists of several **tasks**. Each **task** is handled by a dedicated **processor**, enabling modular and flexible automation.  

Key features include browser automation with Selenium, SSH/Sftp operations, data parsing, file manipulation, database interactions, email sending, HTTP requests, GUI interaction, and integration with AI models like **DeepSeek**, **Gemini**, and **Ollama**. Additionally, it includes **data visualization** capabilities using **Matplotlib** and supports **LLM MCP (Model Communication Protocol)** for interacting with large language models.  

Several screenshots illustrate the tool's overview, UI components, and HTTP-enabled functionality, making it easier to understand its structure and operation.  

## 🔎 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.  

### 🧠 Method/ Approach  
PET - P follows a **modular architecture** centered around three main components:  

1. **Pipeline**: A sequence of **executors** that orchestrate multiple **tasks**, allowing for both **dataset-based loops** and time-driven scheduling (e.g., cron jobs).  
2. **Execution**: A collection of **tasks,** which are executed sequentially or in parallel depending on the use case.  
3. **Processor**: A **single-task handler** responsible for executing specific actions such as file I/O, network communication, or AI model interaction.  

Each **processor** is implemented as a separate module, enabling easy customization and extension. The system also supports **on-demand loading** of processors at runtime, enhancing flexibility.  

For **RPA tasks**, PET-P integrates with **Selenium** for browser automation and uses **pyautogui** for GUI interactions. For **network tasks**, it leverages **paramiko** for SSH/SFTPs and provides **HTTP server support** for exposing execution results as JSON responses.  

Additionally, PET-P supports **AI-Integrated Workflows** through **LLMs** like **Gemmini**, **Deepseek**, and local **Olla** models, utilizing **MCP (Model Communications Protocol)** to enable seamless communication between clients and servers.  

This design allows for **scalability**, **reusability**, and ease of maintenance, making PET-P suitable for complex automation scenarios.  

---

## 🛠️ How to use  
### Installation Steps  
1. Ensure you have **Python 3.x** installed. You can download it from [Python's official website](https:/ / www.python.org / downloads / ).  
2.Install **wxPython** for the graphical interface:  
   - Download the appropriate `.whl` file for your Python version from [wxPython Phoenix snapshot builds](https: // wxpython.org / Phoenix / snapshot - builds / ). Example command for macOS:  
     ```bash
     pip3 install wxPython -4. 2. 3a 1.dev 57 5 7 + 82 b 1 c 7 aa - cp311 - cp 312 - macosx _10 _13 _ universal2.wh l
     ```
3. Install all required dependencies:  
    ```bash  
    pip3 instal - r requirements.txt  
    ```

### Running the Application  
To start the application:  
```bash  
python PETP. py  
```

If issues occur during startup, ensure all dependencies are properly installed. Missing packages can often be resolved by running:  
```
pip3 install xxx
```
where `xxx` refers to the missing package.

### Building Executables  
To generate standalone executables for **macOS** and/or **Windows**:  
``` bash  
python3 PETP _build. py
`` `
The resulting binaries will be placed in the `dist` directory.

---

## 💡 Notes  
- The project currently supports **HTTP services** for returning execution results in JSON format, accessible via port `88 66`.  
- It has been upgraded to **Python v3. 1 3** and includes support for **chromedriver v13 4**.  
- Several **LLMS** are integrated, including **Deep Seek**, **Gemin i**, and locally hosted **O llama** models.  
--- 

## 📘 Citation  
No citation information was provided in the repository.  

--- 

Let me know if you'd like further details or assistance with integrating PET-P into your workflow!