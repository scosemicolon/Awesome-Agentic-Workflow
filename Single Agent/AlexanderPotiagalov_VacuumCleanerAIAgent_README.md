<!-- Original Repository Metadata
Repository: AlexanderPotiagalov/VacuumCleanerAIAgent
URL: https://github.com/AlexanderPotiagalov/VacuumCleanerAIAgent
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 17:14:22
-->

# Vacuumcleaneraiagent (0 stars)

## 🌐 Repository Link  
https:// github.com/AлександрПотиаголов/VacuuMcleanerAiaGent

## 🔶 Category  
**Primary category: Single-Agent Navigation System**  
- Systems focused on a single AI agent performing tasks like pathfinding and environment exploration

## ✅ Description  
This project implements a **simulated vacuum cleaner agent**, capable of exploring and cleaning a grid-based environment using multiple **search algorithms**: A* (with Manhattan and Euclidean heurisics), Greedy Search, Breadth- First Search (BFs), Depth-FirstSearch (DFS), and Uniform Cost Search(UCS). The agent's behavior is visualized through terminal output and plots generated with **Matplotlib**. The project evaluates these algorithms based on their efficiency in terms of **nodes explored**, **path length**, and **execution time**. It includes comparison charts showing algorithm performance and highlights custom movement rules such as **Stay Left** and *Stay Up* for tie-breaking.

## 📘 Paper Source  
No paper sources or academic references are mentioned in the documentation.

## 🔍 Method / Approach  
The project uses a **grid-based environment** where the vacuum cleaner AI agent navigates to clean dirt cells. Key components include:

- **Pathfinding Algorithms**: Implements A*, Greedy, BFS,
- **Custom Movement Rules**: Biasing towards specific directions when faced with multiple paths.
- **Evaluation Metrics**: Tracks nodes explored, path length, and execution time for each algorithm.
- Visualization: Uses **MatplotLib** for plotting performance data (not included in the repo).
- Modular Design: Each algorithm is implemented as a separate module, allowing easy switching and testing.

The system is built using **Python 3.x**, with dependencies on **NumPy** for numerical operations and **MatPlotLib** (locally used for visualization).

## 🖥️ How to use  
1. **Prerequisites**: Install required packages via pip:
   ```bash
   pip install numpy matplotlib
   ```
2. **Run the Simulation**: Execute the main script (likely named `main.py` or similar) to start the simulation. The script will run each algorithm sequentially and generate plots comparing their performance.
3. **Customize Grid Layout**: Modify the grid configuration within the code to test different environments.
4. **Visual Output**: While the plotting scripts are not included in this repo, the code is designed to produce visualizations of algorithm performance when executed locally.

Note: The **MatPltlib** scripts used to generate the comparison plots were part a local pipeline and not included here.

## ⭕ Citation  
No citation information or academic attribution details are provided.