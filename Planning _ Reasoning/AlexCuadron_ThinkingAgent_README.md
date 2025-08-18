<!-- Original Repository Metadata
Repository: AlexCuadron/ThinkingAgent
URL: https://github.com/AlexCuadron/ThinkingAgent
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Autonomous
Summarized on: 2025-07-31 17:13:35
-->

# ThinkingAgent (0 stars)

## 🌐 Repository Link  
https:// github.com/ALEXCUADRON/Thinking Agent

## 💡 Category  
**Primary category: Planning and Reasoning**  
- Systems designed to evaluate and understand reasoning processes in agents or models  
- **Other relevant categories:** Autonomous  

## 📘 Description  
ThinkingAgent is a framework designed to systematically evaluate failure patterns and overthinking behavior in large-language models (LLMs). It provides tools to analyze agent interactions by formatting logs and scoring their reasoning depth. The system helps identify whether models rely on external input, internal reasoning, or a mix of both during task execution.

## 🧾 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.

## 🔍 Method / Approach  
The framework operates through two primary components:  
1. A message formatter (`format_message`) that standardizes interaction logs for consistent processing.  
2. An analyzer (`analyze_agentthink`) that evaluates the reasoning depth of model responses using predefined scoring criteria.  

The system supports configuring LLM parameters such as temperature, max output tokens, and retry policies. It classifies overthinking levels on a scale of 0–10, where:  
- 0−3: Model always interacts with the external environment  
- −7: Model sometimes uses internal reasoning  
- : Model completely relies on its own reasoning  

## ✅ How to use  
### Installation  
1.Clone the repository:  
```bash
git clone https:// github .com/ALEX CUADRON /ThinkingAgent.git
cd thinkingagent
```
2.Install dependencies:  
```
pip install --requirement requirements.txt  
```

### Setup  
Configure the LLL settings in `config.toml`, including the model name, API key, and other operational parameters.

### Execution  
Run the analysis script with the path to interaction logs:  
Python  
```python  
analyze_responses('path/to/logs', iteration_number=1)  
````

## ⚙️ Citation  
No citation information was provided in the repository.