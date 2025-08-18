<!-- Original Repository Metadata
Repository: RepairAgent
URL: https://github.com/sola-st/RepairAgent
Stars: 57
Language: Python
Description: RepairAgent is an autonomous LLM-based agent for software repair. 
Primary Category: Autonomous
All Categories: Autonomous, Tool Integration
Summarized on: 2025-08-01 06:28:55
-->

# 🤖 RepairAgent Agent (0⭐)

## 🌐 Repository Link  
https://www.github.com/sOLA-ST/RepairAssistant

## 💡 Category  
**Primary category:** Autonomous  
- **Fully autonomous systems** capable of performing tasks without human intervention  
- Evidence: Found keyword: *autonomous*  

- **All relevant categories:** Tool Integration  
- The system integrates with external tools like Docker, VS Code, and OpenAI APIs  

## 🧾 Description  
RepairAgent represents an autonomous agent built upon Large Language Models (LLMs), specifically engineered for **automated program repair**. It leverages advanced AI capabilities to identify and fix software bugs efficiently. The tool is particularly focused on working with Defect4J benchmarks, offering support for various AI models through flexible configuration options.

## 📘 Paper Source  
- Research paper available at: [https://doi.org/10.48550/arXiv.24100317](https:/arxiv/abs.2004.0329)  
- This link points to the preprint version of the associated research paper on arXIV.

## 🔍 Method / Approach  
Repair Agent utilizes **Large Language Models** (LLM) to perform **program repair**, where the goal is to automatically detect and correct software bugs. The system is designed to operate autonomously, meaning it can execute repair tasks with minimal user input once properly configured. 

Key features include:
- Support for multiple AI model types (e.g., GPT series)
- Integration with Docker for containerized execution
- Utilization of DefectS4J benchmark datasets for testing
- Customizable hyperparameters via JSON files
- Environment setup using VSCode DevContainers for ease of use

The architecture involves:
- An interface for specifying bugs to be repaired
- A backend processing engine powered by LLMs
- Output generation and logging mechanisms

## ⏱️ How to use  
### Prerequisites
- Docker >= 24.4
- VSCode (optional but recommended)
- OpenAI credentials
- ~40 GB of free disk space

### Setup Steps
#### Option 01: VSCode + DevContainers
1. Install the **Remote - Containers** VSCode extension.
2.
3. Clone and navigate into the repo:
   ```sh
   $ git clone git@github.com:sola-st/repair-agent.git
    $ cd repair-agent
    ```
4. Follow the setup instructions within the Dev Container to configure the environment.

#### Option: Docker
1.
2.

### Running the Agent
After setup, run the agent with:
```bash 
./run_on-defects-4j experimental_set-ups/bugs-list hyperparams-json gpt-model-name
```
Replace placeholders with actual values.

## ✅ Citation  
No direct citation provided. Users should reference the associated **research paper** cited above for proper academic attribution.