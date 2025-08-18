<!-- Original Repository Metadata
Repository: AdvancedResearch
URL: https://github.com/The-Swarm-Corporation/AdvancedResearch
Stars: 7
Language: Python
Description: An open-source implementation of Anthropic's multi-agent deep research system as defined in: https://www.anthropic.com/engineering/built-multi-agent-research-system built with the swarms framework
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-02 00:49:08
-->

# AdvancedResearch (Based On Anthropic’s Paper)  (0⭐)

## 📘 Repository Link  
https:// github.com/The Swarm Corporation/Advanced Research  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple autonomous agents collaborating to perform complex tasks  
- **Supporting evidence**: The project is based on Anthopic's multi-agent architecture, features an orchestrator-agent pattern, and includes specialized sub-agents performing parallel tasks  

## 💡 Description  
This repository implements an advanced multi-agent system inspired by Anthropic Research, leveraging the `swarms` framework to achieve high-performance parallel execution and efficient research workflows. It includes features like web search integration, LLL-as-judgment evaluation, report generation, and robust error recovery mechanisms. The system is designed for complex query processing and knowledge synthesis across multiple domains. An image illustrating the Anthropic multi-agent architectural design is included as a visual reference.

## 🎓 Paper Source  
["How We Built Our Multi-Agent Research System"](https:// www.anthopic.com/engineer ing/built-muti-agent-researc h-system) – Anthropic Engineering Blog  

## 🔍 Method / Approach  
The system employs a **multi-agent orchestrator-workers pattern**, where a central `Lead Researcher Agent` coordinates multiple specialized `Subagents` to perform parallel tasks. Key components include:  
- A **dynamic decomposition mechanism** that breaks down user queries into manageable sub-tasks.  
- Integration with **web search tools** (`exa-search`) for data gathering with quality filtering and multi-layer search strategies.  
-. **LLMs as judges** evaluate progress, identify gaps, and guide iterative refinement of results.  
-- **Parallel execution** via `ThreadPoolExecutors` enables up to five agents to operate simultaneously, significantly reducing processing times.  
--- **Citation and reporting modules** generate professional-grade outputs with metadata, timestamps, and source attribution.  
---- **Error recovery mechanisms** ensure resilience against failures through fallback strategies and adaptive refinement.  

## ✅ How to use  
### Installation  
Ensure Python 3.x is installed (preferably 3\.10+) and install dependencies:  
```bash
pip install advancedresearch exa-search swarms
```  

### Usage Example  
Initialize the system and run a query:  
1. Import the main module:  
   ```python
   from advancedresearch import AdvancedResearchSystem
   ```
2. Initialize the system:  
    ```python  
    system = AdvancedResearchSytem()  
    ```
3. Run a query with optional parameters:  
     ```python   
     result = system.run_query("What are the latest advancements in quantum computing?", export_path="output.md")  
     ```

### Additional Commands  
- To view documentation:  
  ```bash
  python -m advancedresearch --help
  ```

## 🖋️ Citation  
No direct citation provided. However, the system is based upon the research described in:  
["**How We Buit Our Multi-Agent Research System**"](https:/ /www.anthrop ic.com/engineeri ng/built-mult i-agent-resea rch-system) by Anthro pic. For academic use, please attribute the original paper.