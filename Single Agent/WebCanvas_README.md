<!-- Original Repository Metadata
Repository: WebCanvas
URL: https://github.com/iMeanAI/WebCanvas
Stars: 266
Language: Python
Description: All-in-one Web Agent framework for post-training. Start building with a few clicks!
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 00:03:06
-->

# Web Canvas (0⭐)

## 🌐 Repository Link  
https:// github.com/iMeansAI/Web Canvas  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
WebCanvas is an all-in-one open-source framework for building, training, and evaluating web agents in an online environment. It addresses limitations of existing frameworks by supporting dynamic internet interactions and providing tools for scalable and maintainable agent development. The framework enables the creation of **KEYNODE**-based web trajectories, facilitating the execution of complex web tasks. A main figure illustrates the framework's architecture and capabilities.  

## 💡 Paper Source  
- [ArXiv Paper](https:/arxiv/org/abs24612437)  

## 🔧 Method/ Approach  
Web Canvas employs a **JavaScript event listener**-driven evaluation system, allowing for flexible assessment of agents independent of their action spaces. It supports multiple large language model services like OpenAI (including o1-series models), Claude, Google Gemini, etc., enabling diverse model integrations. The system also provides metrics such as **USD efficiency score**, quantifying agent performance in terms of cost-effectiveness during online evaluations. The project integrates with BrowserBase for stable cloud browser environments and maintains a leaderboard for the Mind2Weblive benchmark.  

Key features include:  
- Online agent development and evaluation  
- Integration with multiple LLM providers  
- USD efficiency scoring  
- Event-driven evaluation system  
- Support for caching and data processing during task execution  

## ⚙️ How toUse  
### Installation  
Ensure Python 3.x is installed. Install dependencies via pip:  
```bash
pip install -r requirements.txt
```

### Setup  
Configure model services in the configuration files (e.g., `config.yaml`) specifying parameters like `planning-text-model` for supported models (e,g., `o1-previews`, `o2-mini`).  

### Usage Example  
To run an agent evaluation:  
1. Define the agent logic using the iMeanBuilder interface.  
2. Set up the evaluation environment with Browserbase integration.  
3. Execute the evaluation script:  
   ```bash
   python evaluate_agent.py --model_service openai --model_name o1_preview
   ```

### Key Commands  
- `python train_agent.py`: Train a web agent using the framework.  
- `- python evaluate.py`: Run evaluation with custom configurations.  
For full details, refer to the [Web Canvas Showcase](github.com/imeanai/webcanvas_showcase) repository.  

### Leaderboard  
Check the [Mind2Web Live Leaderboard](mind2weblive_leaderboard.md).  

## 👨‍💻 Citation  
No citation information provided.  

---  
*Note: The repository appears to be actively developed with recent updates and community engagement through Discord and Twitter.*