<!-- Original Repository Metadata
Repository: ThinkingAgent
URL: https://github.com/AlexCuadron/ThinkingAgent
Stars: 91
Language: Shell
Description: Systematic evaluation framework that automatically rates overthinking behavior in large language models.
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 03:42:58
-->

# ThinkingAgent (0 stars)

## 🌐 Repository Link  
https:// github.com/ALEXCUADRON/Thinking Agent

## ✅ Category  
**Primary category: Planning and Reasoning**  
- Systems designed to assess and analyze reasoning processes in artificial intelligence systems  
- **Other relevant categories:** Autonomous  

## 📘 Description  
ThinkingAgent is a framework designed to systematically evaluate failure patterns within large language model (LLM) agents by analyzing their reasoning behavior during task execution. It provides tools for formatting interaction logs and assessing levels of overthinking or reliance on internal versus external reasoning. The framework supports automated scoring of agent responses based on predefined criteria.

## 🧪 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.

## 🔍 Method / Approach  
The framework employs a two-step process for evaluating agent reasoning:

1) **Log Processing**: Uses `format_messages.py` script to convert raw interaction logs (from agent-task executions) into a consistent, machine-readable format suitable for further analysis.

2) **Reasoning Analysis**: Utilizes `analyze_Overthinking.py`, which applies a scoring mechanism to determine the degree of internal vs. external reasoning used by the agent. Scoring ranges from 0–10, where:
   * 0−3: Agent consistently interacts with the external environment.
   * **4−7**: Agent occasionally engages in internal reasoning.
   **8−10**: Agent primarily relies on its own internal reasoning.

The system also includes configurable parameters for setting up the underlying LLM (e.g., model type, API key, temperature, token limits), allowing flexibility in deployment across different environments.

## 💡 How to use  
### Installation  
1. Clone the repository:
   ```bash
   git clone https:// github .com/Alex Cuadron /ThinkingAgent.git
   cd ThinkingAgent  
   ```
2. Install dependencies:
   ```
   pip install - r requirements.txt  
   ```

### Configuration  
Edit the `config.toml` to specify the desired LLM model and other parameters:
```tom
[ llm ]
model = “ claude- 3- 5- sonnet- 2 02 41 0 22 ”
api_key= “”  # Should be set via environment variables
temperature= 0 .0
...
```

### Execution  
Run the analysis tool using:
```python  
analyze_responses(“ path /to /interactions”, iteration_number= None )  
```
This will process all files in the specified directory and generate overthinking score outputs.

## ⚙️ Citation  
No citation information was included in the repository.