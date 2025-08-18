<!-- Original Repository Metadata
Repository: self_improving_coding_agent
URL: https://github.com/MaximeRobeyns/self_improving_coding_agent
Stars: 46
Language: Python
Description: A coding agent framework, that works on its own codebase.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Human-in-the-Loop
Summarized on: 2025-08-01 07:38:09
-->

# remember the importance of activating a virtual environmen (0⭐)

## 🌐 Repository Link  
https:// github.com/ Maxime Robeyns/ self_improvising_coding_agnt

## 💡 Category  
**Primary category: Planning and Reasoning**  
- Systems designed for iterative improvement through evaluation and refinement  
- **Other relevant categories:** Human-in-The-Loop  

## 📘 Description  
This repository implements a **self-improving coding agent**, which operates in an iterative loop to enhance its performance over time. The agent evaluates itself on benchmark tasks, stores results, improves its codebase, and repeats the process. A diagram titled *Agent Loop* illustrates the workflow, showing the cycle of evaluation, improvement, and re-evaluation. The system also includes an interactive interface for monitoring agent behavior during execution.

## 🧾 Paper Source  
[Workshop paper]( https:// openreview.net/ pdf?id=r ShJCy LsOr )

## 🔍 Method/ Approach  
The system uses a **loop-based architecture** where the agent continuously refines its capabilities through self-assessment and modification. Key components include:  
- Benchmark evaluation to measure performance  
- Storage of results for tracking progress  
- Execution of the agent within its own environment to drive improvements  
- Integration with multiple LLM providers (e.g., Anthropic, OpenAI, Google Gemini) via API keys  
- Interactive visualization tools to monitor agent execution and trace events  

The agent is implemented in Python and relies on Docker for isolated execution. It leverages external APIs for model inference and has configurable settings for benchmark selection and worker management.

## ✅ How to use  
1. **Clone the repository**  
   ```bash
   git clone https:/ /github.com/Ma ximeRob eyns/self improving_coding_a gent
   ```

2. **Set up environment variables**  
    Export API keys for desired LLM services (e. g., `ANTHROPIC API KEY`, `OPENAI API KEY`).  
    Replace credentials in `sand box/GOOGL E_APPLICATION_CREDENTIA LS.json` for Google Gemini.

3. **Build the Docker image**  
     ```bash  
     make image  
     ```
     For Apple Silicon machines:  
     `make image mac`

4. **Install dependencies**  
      ```bash   
      pip install - r base_agent/requi rements.txt  
      pip instal l sweb ench
      ```

5. **Run the agent interactivel y**  
       ```bash    
       make int  
       ```
       Then execute:  
       `python - m agent_code.ag ent -- server true - p "<initial request>"`

6. **Execute the self- improvement loop**  
        Ensure benchmarks are enabled in `bas e_agent/src/ benchmarks/__init__ py`. Run:  
        ```bash 
        python runner.py  
        ```

## 🖋️ Citation  
No citation provid ed