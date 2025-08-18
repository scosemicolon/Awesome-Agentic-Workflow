<!-- Original Repository Metadata
Repository: autograms
URL: https://github.com/autograms/autograms
Stars: 52
Language: Python
Description: Framework for coding stateful LLM chatbots and agents
Primary Category: Autonomous
All Categories: Autonomous, Human-in-the-Loop, Planning & Reasoning
Summarized on: 2025-08-01 06:55:50
-->

# AutoGrams (0 stars)

## 🌐 Repository Link  
https:// github.com/ autograms / autograms

### 🏹 Category  
**Primary category: Autonomous**  
- Systems that operate independently without human intervention  
- **Key evidence**: The project emphasizes autonomous behavior through stateful chatbots that evolve based on decisions and user interaction  

- **Relevant categories**:  
  - **Human-in-the-loop**: The Seed Agent (Asа) provides assistance and explanation, indicating collaboration between humans and the system  
  — **Planning & Reasonning**: Dynamic control flow and LLM-driven decisions suggest reasoning and planning capabilities within the system  

## 📘 Description  
AutoGRAMs is a **Python library** designed to represent chatbots using **stateful, continuous-running programs**. It enables precise control over prompts and conversation memory, allowing chatbots to adapt dynamically based on program state and user input. The system supports features like saving/resuming program state, dynamic control flow with constructs like GOTO, and visualization of conversation flows. A Seed Agent named Asa assists users in designing chatbots, answering questions, and writing code.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔍 Method/ Approach  
AutoGrams uses a unique **@autograms\_function() decorator** to enable non-standard Python functionalities such as:  
- Saving and loading program state mid-executions  
- Jumping to predefined locations in the program  
- Managing memory and conversation persistence  
- Integrating with LLM-based decision-making to guide conversations dynamically  

The system operates as a **state machine**, where each user input triggers a transition between states, maintaining context and adapting the conversation accordingly. It supports multiple backends for LLM inference, including HuggingFace, LocalAI, and LiteLLM, offering flexibility in deployment and model choice.

## ✅ How to use  
### Installation  
Install via pip:  
```bash
pip instal autograms  
```

Or from source:  
1. Create and activate conda env:  
   ```bash
   conda create -- name test_autogram python= 3. 9  
   con da activate test_autog ram  
   ```

2. Clone and install:  
    ```bash  
    git clone https: //github.com /autograms /autogram s .git  
    cd autograms   
    pip install .  
    ```

### Running the Seed Agent  
1 Set API key (for OpenAI or other services):  
   ```
   export OPENAI_ API_KEY = <your key>
   ````

2 Run the Seed agent:  
```
pytho n run_autogram.py
```  

### Running Examples  
Navigate to the `/ examples` directory and run:  
`python run_auto gram.py -- api_key_file -- example_n`  

Ensure Graphviz is installed for visualization:  
On Linux:  
`sudo apt install grafviz`

## 🎓 Citation  
No citation information was provided in the repository.