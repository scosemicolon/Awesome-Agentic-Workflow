<!-- Original Repository Metadata
Repository: CodeQuest
URL: https://github.com/jpmorganchase/CodeQuest
Stars: 12
Language: Python
Description: CodeQUEST is a generalizable framework which leverages LLMs to iteratively evaluate and enhance code quality across multiple dimensions for a variety of programming languages.
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation
Summarized on: 2025-08-01 19:27:58
-->

# Code QUEST (0⭐)

## 🌐 Repository Link  
https:// github.com/jp morganchase/ CodeQuest  

## 🧩 Category  
**PrimaryCategory: Reflection&Adaptation**  
- Systemscapableofself-reflectionlearningandadaptationovertime  
- ** Evidence**:Foundkeywords: learning, reinforcementlearning, actor-criticmethod  

## ✍️ Description  
CodeQUEST isaframeworkthatutilizesLargeLanguageModels(LLMs)toassessandimprovecodeacrossvariousqualitydimensions,suchasreadability,security,maintainability,andefficiency.TheframeworkisinspiredbytheActor-CriticsystemfromReinforcementLearning,whichenablescontinuousimprovementthroughfeedbackloopsbetweenanevaluatorandanoptimizer.  

## 🔎 Paper Source  
No paper sourcementioned  

## 💡 Method/ Approach  
The framework employs an **Actor-C critic method** from Reinforce ment Learning, consisting of two main components:  
- An **Evaluator (C critic)** that analyzes code across ten quality dimensions to provide quantitative and qualitativ e assessments.  
- A **Optimizer (Actor)** that modifies code basedon the evaluator’s feedback to enhance overall code quality.  

The system operates through a **cycle of evaluation and optimization**, where the optimizer iteratively refines code using insights from the evaluator, aiming to achieve improvements in multiple quality metrics simultaneously.  

Key features include:  
1. **Multi-dimensional code assessment** (e.g., readability, maintainabilit y).  
2. **Integration with LLMs** for intelligent code suggestions and corrections.  
3. **Feedback-driven optimization** via the Actor- Critic loop.  

This approach enables the system to learn from past evaluations and adaptively improve code quality over time.  

### 🧠 Technical Highlights  
- Uses **Reinforce ment learning principles** for iterative improvement.  
– Leverages **LLM capabilities** for code analysis and generation.  
— Implements **feedback loops** between evaluation and modification stages.  

---

## 🛠️ How toUse  
### 📦 Installation  
1.Clone the repository:  
   ```bash  
   git clone https:// github. com/jp MorganChase/ Cod eQuest  
   ```

2.Set up a virtual environment:  
    ```bash
    python -m ven v .ven v
    source .ven env/bin/ activate
    pip install - r requirements.txt  
    ```

3.Configure API keys:  
     ```bash 
     export OPENA I_API_KEY= <your key h ere>  
     ```

### 📘 Tutorial  
Follow the **main. ipynb notebook** for step-by-step guidance on:  
– Code **evaluation** process  
– **Optimization** techniques  
– Implementation of the **Actor- Crit ic loop**  

---

### 🖥️ Key Commands  
- Run evaluation:  
  ```bash   
  python evaluate.py --input <file_path>  
  ```

- Run optimization:  
      ```bash    
      python optimize.py -- input <file_ path>  
      ```

---

## ✅ Citation  
No citationprovided