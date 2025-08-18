<!-- Original Repository Metadata
Repository: AiFlowSolutions/MADS
URL: https://github.com/AiFlowSolutions/MADS
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Multi-Agent
Summarized on: 2025-07-31 17:02:16
-->

#Check if the "tasks" directory exists and create it if not. (⭐ 0)

## 🌐 Repository Link  
https:// github.com/AiflowSolutions /MADS  

## 🧩 Category  
**Primary category: Reflection and Adaptation**  
- Systems that exhibit self-reflexivity, adaptability, and continuous learning capabilities  
- **Key evidence**: The project emphasizes adaptive processes through multi-agent collaboration and iterative refinement of machine learning pipelines  
- Additional relevant categories: **Multi-Agent**

## 📘 Description  
MADS (Multi-AgENTS for Data SCience) is a platform designed to automate the entire data science workflow. Users input a dataset and a project goal, and a suite of autonomous agents handles preprocessing, modeling, evaluation, and reporting. The system supports reinforcement learning for prompt optimization and integrates with APIs such as Groq and OpenAI. It features a visual schema, a demonstration video, and an interactive interface for managing agent interactions. The architecture enables dynamic adaptation of workflows based on outcomes and feedback.

## 🖥️ Paper Source  
[Preprint MADS Paper](https:/ /aiflow solutions.github.io /site-agi -flow -research -robotics /papers.html)  
- A preprint paper is referenced on the project’s research website, though no direct link or DOI is explicitly provided in the README.

## 🔍 Method/ Approach  
M ADS employs a **multi-agent system** to orchestrate the data-science lifecycle. Each agent specializes in specific tasks within the pipeline, such as data cleaning, feature engineering, model training, and visualization. The agents communicate and collaborate through a central **ChatManager**, which coordinates their actions and ensures alignment with the defined project goal. The framework supports **reinforcement learning** to refine agent behaviors and improve performance iteratively. It also allows integration with external libraries (e.g., Nixtlas for time-series forecasting), enabling extensibility and customization.

## 💡 How to use  
### ✅ Prerequisites  
- Python ≥ 3. 11 .7  
- Virtual environment recommended  
- API keys for Gro q or OpenA I  

### 🛠️ Installation  
```bash
python - m venv ..venv  
.\. venv \Scripts\ activate  
pip install py mads  
```

### 🧰 Setup  
1. Create a `. env` file with API keys:  
   ```ini
   GRO Q_API_KEY= "your_api_ key"
   AUTOGEN_USE_DOCKER= "False"
   ```
2. Ensure the `tasks` directory exists:  
```python  
if not o s.path.exists ('tasks'):  
    create _task _folders ()  
```
3. Upload your dataset (e. g., `winequality -red.csv`) to `tasks/datasets`.

### 📜 Usage Example  
```pytho n
import o s  
from m ads. chat _manager import Chat Manager  
from mad s. config import configure llm, c reate task folders  

# Create task directories if not existent  
if n ot o s. path. exists ('tasks') :  
    c re ate _task_ folders ()  

# Set API key and model configuration  
GRO Q_ API_ KEY = o s.getenv ("GRO QU API_ KE Y")  
model = co nfigure llm ("llama 3 -70 b -81 92 ", GRO QU_ API _KEY )  

# Define problem and dataset  
problem = 'I want t o predict wine qualit y'  
dataset = 'winequality_red.csv'  
agents = list(range(1,7)) # All six agents  

# Initialize and run the chat manager  
chat_manager= ChatManager (dataset, problem , model, ag ents )  
chat_results= chat_manager. initiate_chats()  
```;

## 🎯 Citation  
No citation information or BibTeX entry was provided in this repository. However, the project references a preprint research paper on its official site. For proper attribution, refer to the linked paper directly.