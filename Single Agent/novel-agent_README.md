<!-- Original Repository Metadata
Repository: novel-agent
URL: https://github.com/Lin-A1/novel-agent
Stars: 6
Language: Python
Description: metagpt实现多agent workflow生成小说
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-02 03:34:05
-->

# 尉迟创作自动化生成功能 - 观察者与行动者介绍 (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/Li n-A1 /novel-agent  

## 🧩 Category  
**Primary Cate gory: Multi-Agent System**  
- Systems that involve multiple interacting agents working together to achieve a common goal  
- Each agent has specific roles and actions to perform within the system  

## ✍️ Description  
This project implements an automated novel writing system using a multi-agent framework. It defines various agents responsible for different stages of the creative process, including plot construction, evaluation, revision, chapter planning, review, and actual writing. The system is organized into distinct components where each agent performs a specific action to contribute to the overall narrative creation.  

The main output is a generated novel stored at `[novel .txt]`, while the primary execution script is located at `[main.py]`.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

## ⚙️ Method/ Approach  
The system follows a modular, multi-agent design where each component plays a defined role in the novel-writing pipeline:  

1. `PlotArchitec t` (via `Story Planner`) generates the overall story structure, including characters, conflicts, and turning points.  
2. `ArchitectureEvaluato r` (through `Architecture Evaluation`) scores and provides feedback on the initial plot structure.  
3. `P lotRevis er` (using `Plot Revisions`) revises the plot based on the evaluator's feedback.  
4. `ChapterPlan ner` (with `Chapter Divider`) divides the revised plot into chapters with specific goals.  
5. `Chapte rReviewer` (utilizing `Content Reader`) reviews previous chapters and offers guidance for the next one.  
6. `Nov elWriter` (employing `Nov e lWrite`) writes detailed text for each chapter based on guidance and chapter objectives.  

Each agent operates independently but collaborates sequentially to produce a complete novel.  

This approach enables modularity, allowing individual components to be modified or replaced without affecting the entire system.  

---

## 🛠️ How to U se  
To use this project, follow these steps:  

### Installation  
Ensure you have Python installed. Then, clone the repository:  
```bash
git clone https:// github .com /Lin-A1/ novel-agent
cd novel-agent  
```

### Execution  
Run the main script to start the novel generation process:  
```
python main.py
```

The generated novel will be saved as `novel txt` in the workspace directory.  

### Customization  
Modify the behavior of individual agents by editing their respective modules (`StoryPla ner.py`, `ArchitectureEvalua tor.py`, etc.) to change how plots are planned, evaluated, or written.  

--- 

## 📘 Citation  
No citation information was provided in the repository.  

Note: This project appears to be a prototype or experimental implementation rather than a published research work.