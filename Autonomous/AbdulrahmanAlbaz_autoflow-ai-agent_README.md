<!-- Original Repository Metadata
Repository: AbdulrahmanAlbaz/autoflow-ai-agent
URL: https://github.com/AbdulrahmanAlbaz/autoflow-ai-agent
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-07-31 16:26:10
-->

# 🚫 AutoFlow - AI-Powerd Python Workflow Generators (0 stars)

## 🌐 Repository Link  
https:// github.com/ Abdu rahmanAl baz/ autoflow- ai-agent  

## 🎯 Category  
**Primary category: Autonomous**  
- Systems designed to operate independently without continuous human intervention  
- **Other relevant categories:** Planning &Reasoning  

## ✅ Description  
AutoFlow is an **AI-powered Python workflow generator** that leverages **GPT-3.5 or GPT4** through the OpenAI APIs to convert natural language task specifications into executable Python scripts. The tool offers two modes: **basic mode** which generates single scripts, and **agents mode** that breaks tasks into modular components for more complex automation scenarios. This project demonstrates how large language models can be applied in software development to automate repetitive tasks and streamline workflow creation.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔧 Method / Approach  
The system utilizes **LLMs (Large Language Models)** such as GPT3.0/GPT4 via the OpenAPI to interpret user-provided task descriptions. These descriptions are then processed through custom prompt templates to generate either a single script or multiple modular agent-based scripts. Key components include:
- **CLI interface** using `argparse`
- **Prompt engineering** to guide model responses
- A **modular structure** allowing for easy expansion and reuse of agent scripts.
- **Environment variables** for secure handling of sensitive data like API keys.

## ✈️ How to use  
### Installation  
1. Install required packages:  
   ```bash
   pip install - r requirements.txt  
   ```

### Configuration  
2. Set up your OpenAPI key in a `.env`:  
   ```
   OPENAI_API KEY = sk- xxxxxxxx xxxxxxxxxx xxxx xx
   ````

### Execution  
3. Run the CLI with a task and mode:  
    ```bash  
    python main.py - task "Read CSV → calculate average" - mode basic  
    ```

#### Example Outputs:
- Basic mode: generates a single file `generated _script.py`  
- Agents mode: creates multiple files under `agents /` directory for each step.

## ⚙️ Citation  
No citation information or academic attribution details were included in the repository.