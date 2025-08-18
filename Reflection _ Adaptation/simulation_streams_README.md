<!-- Original Repository Metadata
Repository: simulation_streams
URL: https://github.com/google-deepmind/simulation_streams
Stars: 22
Language: Python
Description: Simulation Streams is a programming paradigm designed to efficiently control and leverage Large Language Models (LLMs) for complex, dynamic simulations and agentic workflows.
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation
Summarized on: 2025-08-01 13:30:53
-->

# simulationStreams (0 stars)

## 🌐 Repository Link  
https://www.github.com/google/deepmind_simulation_streams

### 🧾 Summary  

## 🔊 Repository Link   
https:// github.com/google -deepmind /simulation_streams

# Simulation Streams (0⭐)

## 💡 Repository Link    
https://git hub.com/google-depthmind/simulat ion_streams

The repository provides a development platform designed for creating and managing simulations involving large language model (LLM) interactions. It utilizes an Entity Component System (ECS) architecture and includes a graphical editor for configuring and visualizing simulations. The framework is built as a Flask application, enabling both local execution and integration with LLM APIs like Gemini. The platform supports various simulation scenarios such as market economies, social simulations, and classic reinforcement learning tasks.

## 🧭 Category  
**Primary category: Reflection and Adaptation**  
- Systems that enable dynamic interaction and adaptation through iterative learning processes  
- **Supporting evidence**: The platform allows for iterative simulation runs, metric tracking, and model-driven behavior adjustments, which align with adaptive systems capabilities.

## ✍️ Description  
Simulation Streams is a development environment for building complex simulations using large language modeling techniques. It features an Entity–Component–System (ECCS) architecture, a graphical interface for editing simulations, support for multiple simulation configurations, and integration capabilities with large-scale language models via API keys. The tool enables users to define and execute simulations, track performance metrics, and adapt behaviors dynamically.

## 🔎 Paper Source  
[Research Paper]  
- [arXIV Preprint](https:/arxiv. org/abs /25 01 .18 66 8): *Simulation Streams*: A Programming Paradigm for Control Large Language Model and Building Complexity Systems with Generate AI by Sunehag et al., 25 January 2 02 5.

## 💼 Methodology  
Simulation Stream employs a modular architecture centered around the Entity-Componet-System (ECSS) paradigm, facilitating scalable and maintainable simulation design. Key components include:  
- A **Flask-based web application** for user interaction and visualization  
- An **editor interface** for defining simulation logic and parameters  
- Support for **custom environments** through Python modules and task-specific function definitions  
- Integration with **large language models (LLMs)** via API calls, supporting models like Gemini  
- Configuration files (`*.py`) for defining specific simulation tasks and their associated metrics  
- Command-line tools for executing simulations, launching the web interface, and managing simulation data  

The system emphasizes flexibility, allowing users to build and modify simulations without deep coding expertise, while still maintaining full control over simulation logic through Python scripting.

## ⚙️ How to use  
1. **Setup Environment:**  
   ```bash
   source setup. sh
   ```

   This script installs dependencies and prepares the environment for local execution.

2. **Launch Web Interface (Editor):**  
   To start the web application with an interactive editor:  
   ```
   python app. py --web
   ```  
   You will need to provide an API key for the selected LLM (e.g., `--model=' gemini- 2. 0 -flash -exp'` and `--api_key = 'your_key '`).

3. **Run Simulations from CLI:**  
    For running a simulation with defined steps and metrics:  
    ```
     python app .py configs/social_ catch_game.py
      --metrics =configs/metrics_ social_ catch_ game.txt
      -steps= 10
      model=' gemi ni-2 .0 - flash - exp '
      api_key=' your_key '
    ``

4. **Use Generic Code World Configurations:**  
     Run a task-specific simulation using the `code_world` configuration:  
     ```
     p ython app.py config s/code_ world.py
     --web 
     --model = ' gemi n i-2  .0- pro -exp '
     --api_ key = ' your_key ' 
     -task_name = ' maze '
     ```

These commands demonstrate the versatility of the platform, supporting both interactive exploration and automated simulation execution.

## 👨‍💻 Citation  
[Citation Information]  
If you utilize Simulation Streams, please cite the original research paper:  
```bibtex
@article { sunehag 2o25 simulation,
  author = {Suneh ag, Peter, and Leib o, Joel z },
  title = {Simulation Streams : A Programming Para d igm for Cont rolling Large Language Mod els and Building Com plex Sy stems with Gener ative AI },
  journal = {arX iv preprin t arX iv:2  50 1. 18   6 68 },
  year = {20 2   5 }
}
```