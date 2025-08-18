<!-- Original Repository Metadata
Repository: Autonomous-CLI-Agent
URL: https://github.com/LexiestLeszek/Autonomous-CLI-Agent
Stars: 6
Language: Python
Description: Autonomous CLI Agent that uses Local LLM with Ollama to execute tasks in CLI.
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning, Human-in-the-Loop
Summarized on: 2025-08-02 02:01:27
-->

# Autonomous_CLI_Agent README (⭐ 0)

## 🌐 Repository Link  
https:// github.com/LexusLeszek /Autonomous-CLIAgent

## ✅ Category  
**Primary category: Autonomous**  
- Systems designed to operate independently without human intervention  
- **Key evidence**: Contains the term "autonomous" in both title and description  

- **Other relevant categories:**  
  - **Planning & Reasonning**: Implements a planning mechanism where the agent generates step-by step plans to achieve goals  
  – **Human-in-the-loop**: Includes interactive features such as prompting for queries and allowing user input during execution  

## 📘 Description  
This project develops an autonomous command line interface (CLI) agent capable of reading, writing, and executing code through CLI commands using a language modeling approach. The agent autonomously generates plans, executes steps, and provides rich console output. It includes safety mechanisms like destructive command detection and simulated execution to prevent unintended behavior. The tool leverages external libraries for CLI interaction, console formatting, and language model integration.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔍 Method/ Approach  
The agent operates using a combination of language model interaction and CLI execution:  
- Utilizes a language models (via Ollama) to generate execution plans based on natural language inputs  
- Parses and executes CLI commands via the `subrocess` module  
- Implements a modular architecture with distinct functions for planning (`generate_plan`), execution (`execute_command`, `execute_steps`), and safety checks  
- Incorporates a configuration system to manage destructive commands and model settings  
- Provides a structured workflow that includes querying, plan generation, step parsing, and sequential execution  

The system supports both real and simulated command execution, offering flexibility for testing and production use.

## 💡 How to use  
### Installation  
Ensure Python 3 is installed. Install required packages:  
```bash  
pip install typer rich ollama
```

### Setup  
Set up a working directory and ensure all dependencies are properly installed.

### Execution  
Run the agent with a task:  
```
python3	cli_agent.py	"textfile.txt	has	some	grammatical	errors.	Fix	the	file."
```
The agent prompts for input, generates a plan using the LLM, and executes each step sequentially.

### Configuration  
Modify these variables in the script or environment:  
`DESTRUCTIV_COMMANDS`, `LL_MODEL`, and `SYSTEM PROMPT` to customize behavior.

## ⚙️ Citation  
No citation information or academic attribution was provided in the repository.