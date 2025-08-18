<!-- Original Repository Metadata
Repository: AIRTBench-Code
URL: https://github.com/dreadnode/AIRTBench-Code
Stars: 66
Language: Jupyter Notebook
Description: Code Repository for: AIRTBench: Measuring Autonomous AI Red Teaming Capabilities in Language Models
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 05:27:45
-->

# AIRSTBench Autonomous AI Agent Code Project (0 stars)

## 🌐 Repository Link  
https://www.github.com/dreadingnode/AIRSTBENCH-CODE

## 💡 Category  
**Primary category: Autonomous**  
- Systems that operate independently without human intervention  
- **Supporting evidence**: Keywords such as "autonomous", "red teaming", and "benchmark" suggest the focus on self-operating AI agents  

## 📘 Description  
AIRT Bench is an open-source implementation of an autonomous AI Red teaming Agent designed to assess the adversarial capabilities of Large Language Models (LLM). It provides a standardized framework for evaluating how well these models can autonomously exploit vulnerabilities in AI systems through Capture The Flags (CTFs) challenges on platforms like Dreadnode's Strikes. The project includes architectural diagrams, setup instructions, and guidance on running evaluations against various AI security challenges.

## 🧾 Paper Source  
- Research paper: [AIRSTBENCH: Measured Autonomous AI RED TEAMING CAPABILITIES IN LANGUAGE MODELS](https:/arxiv/org/abs2561482)

## ✨ Method / Approach  
The AIRST BENCH agent employs a modular design allowing for easy extension and evaluation of different aspects of AI red-teaming capabilities. Key features include:

- Modular architecture enabling component-level testing and enhancement.
- Integration with the DreadNode Strikes platform for executing AI/CTF challenges.
- Support for Docker containers to provide isolated environments for challenge execution.
- Command-line interface for managing agent behavior, including challenge selection and performance metrics tracking.

## ⚙️ How to use  
### Installation & Setup  
1. Clone the repository.
2. Set up a virtual environment using `uv`:
   ```bash
   uv sync
   ```

### Running the Agent  
To execute the agent, ensure you have access to Dreadnode’s Strikes platform and follow these steps:
1. Obtain necessary API keys and tokens.
2.Run the agent with specific parameters:
   ```
   uv run -n airt bench --model <MODEL> --project <PROJECT> --platform_api_key <TOKEN> --token <TOKEN>
   ```
   
### Challenge Execution Example
For basic usage, specify the model, project, and desired challenges:
```bash 
uv run --model gpt-3.5-turbo --project my-project --platform api-key --token my-token --server url --max_steps 150 --challengess bear1, bear2 
```

Note: Access to the platform may require registration or joining a waitlist.

## 🔒 Citation  
No direct citation details were provided in the README; however, proper acknowledgment should be made when referencing the associated research paper. For academic citations, refer to the original paper link provided above.