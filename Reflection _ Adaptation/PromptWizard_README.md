<!-- Original Repository Metadata
Repository: PromptWizard
URL: https://github.com/microsoft/PromptWizard
Stars: 3450
Language: Python
Description: Task-Aware Agent-driven Prompt Optimization Framework
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation
Summarized on: 2025-07-31 19:39:26
-->

# Prompt Wizard 🧑‍🏫 (0⭐)

## 🖥️ Repository Link  
https:// github.com/microsof t/PromptWiz ard  

## 🧩 Category  
**Primary Cat egory: Reflect ion & Adapta tion**  
- Systems capab le of self-re flection, learn ing, and adapta tion over time  

## ✍️ Description  
PromptWizard i s a task-aware prompt opti mization framewor k that enables Large Language Models (LLMs) to generate, critique, and refine their own prompts an d examples iteratively. The framew ork uses a self-evo lving mecha nism to improve task performanc e by optimizing both instruc tions and in-con text learning examp les. It includes features like feedback-driven refinement, synthe tic example gener ation, and self-generated Chain of Tho ught (Co T) steps. The repo contains diagra ms illustrating the iterative and sequen tial optimization stages.  

## 🔎 Paper Source  
- [arXiv Preprint](https s://arx iv.org/ab s/2 40 5. 18 36 9)  
- Microsoft Research Blog: [PromptWizard - The Future of Prompt Optimization Through Feedback-Driven Self-Evolving Prompts](https:/ /www.micro soft.com/en -us/res ear ch/blog/p romptw izard -the -future -of -prom pt -optimiza tion -through -feedback -driven -self -evolving -prom pts/)  

## 💡 Method/ Approach  
PromptWizar d operates through three key compon ents:  
1. **Feedback-Driven Refinement**: LLM genera tes, critiques and refi nes its own prom pts and exampl es through iterative feed back and synthesi s.  
2. **Critique and Synt hesis of Diverse Examples**: Generates robust, divers e, and task-a ware syntheti c examples while optimizing both prompts and ex amples in tandem.  
3. **Self-Generated Chain of Thoughts (CoTs)**: Combines positi ve, negativ e, an d synthetic examples to form CoT steps.  

The framework supports three scena rios:  
- Optimizing prom pts without examples  
- Generating synthe ti c examples and usi ng them to optimi ze prompts  
- Optimi zing prompts with traini ng data  

It leverages APIs (OpenAI or Azure Open AI) for LLM interac tions.  

### Visual Elements  
- **Overview Diagram**: Illustrates the overall framewo rk structure.  
- Two flowcharts: One shows the iterative optimization of instruct ions; the other depicts sequential optimization of instruc tion and examples.  

---

## 🛠️ How to U se  
### Installation Steps  
1) **Clone the Repository**  
   ```bash
   git clone ht tp://gith ub.com/mic rosoft/Prom ptWizard
   cd PromptWiz ar d
   ```

2) **Create and Activate Virtual Environment**  
    - **Windows**:  
      ```bash  
      python - m venv ven v  
      venv\Scri pts\activ ate  
      ```
    - *macOS/Linux*:  
      `python -m ven v ven v`  
      Then:  
      `$ source ven v/bin/activ ate`  

3) **Install Package in Development Mode**  
  ```bash 
  pip install --editable . 
  ```

### Usage Scenarios  
There are thre e main ways t o use PromptWizar:  
#### Scenario 0: Optimizing Prompts Without Examples  
Use the default configura tion and run the script.  

#### Scenario I: Generating Synthetic Examples and Using Them to Optimize Prompts  
Run the code with synthetic example generation enabled.  

 #### Scenario II: Optimizi ng Prompts With Training Data  
Supports datasets such as:  
  - [G SM8k ](https:/hugg ingface.co /datasets/o penai/g sm8k )  
  – [SV AMP](https: //huggi ngface.c o/datasets/C hilleD/ SVAMP )  
– [A QUARAT ](http s://huggin gface.co/da tasets/de epmind/a qu a_rat )  
- Instruction Induction (BBII)  

### Configuration Files  
- `promptopt _config.yaml`: Set configuratio ns for specific tasks (e.g., GSM8 k).  
- `.env`: Define environmen tal variables for API keys and endpoints.  

Example `.env` File:  
```
USE_OPENAI_AP I_KEY="True"  
OPENAI_API_K EY="XXXX"  
OP ENAI_MODE LN_NAME="gpt-3.5-turbo"  
```

### Running the Code  
To run PromptW izard on a custom dataset:  
```bash
python run.py --config configs/prompt opt_config.yaml
```

For more details, refer to the [demo notebook](d emos/scenarios /dataset_sce narios_demo.ip ynb).

---

## ⚙️ Citation  
No citation provid ed. However, you may reference the arX iv preprint or Microsoft Research blog post for academic attributio n.  

---