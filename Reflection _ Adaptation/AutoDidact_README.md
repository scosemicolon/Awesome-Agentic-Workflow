<!-- Original Repository Metadata
Repository: AutoDidact
URL: https://github.com/dCaples/AutoDidact
Stars: 649
Language: Jupyter Notebook
Description: Autonomously train research-agent LLMs on custom data using reinforcement learning and self-verification.
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Autonomous, Planning & Reasoning
Summarized on: 2025-07-31 21:46:57
-->

# ** AutoDidact : BootstrAPPING Search Through SELF-Verification ** (0⭐)

## 🌐 Repository Link  
https:// github.com/dcaples/AutodidacT

## 💡 Category  
**Primary category: Reflection and Adaptation**  
- Systems that engage in self-refection, learning and adaptation through iterative processes  
- ** Evidence: ** Keywords such as *learning*, *self-verification*, *feedback loop*, and *adaptive search* indicate the system's capacity for self-improvment  

- ** Additional relevant categories: ** Autonomous, planning and reasoning  
- The system operates independently without human intervention, demonstrating autonomy.  
- It involves planning search strategies and reasoning about information retrieval, indicating planning and logical reasoning capabilities.

## 📘 Description  
AutoDid act is a research project focused on enabling small large language models (LLMs) like Llama 8B to autonomously improve their research and problem-solving abilities. The system allows the model to generate self-created questions and answers, perform autonomous verification, and refine its search skills through reinforcement learning (RL). The process is fully local and uses open-source tools, making it accessible even on a consumer-grade GPU like the RTX40 90. A demonstration shows significant improvement in accuracy after only 10 steps, highlighting the effectiveness of the method.

## ✅ Paper Source  
No paper sources were explicitly mentioned in the README. However, the project builds upon [Unsl oth's Efficient R1 Reasoning code]( https:// unsloth .ai /blog /r1-reas oning ), which may reference related research.

## 🔧 Method/ Approach  
AutoD idact employs a combination of self-generation, reinforcement learning and semantic search to enable autonomous learning and reasoning. Here's a breakdown of the core components:

1.  **Self-bootstrapping**: Llama8B generates its own question-answer (QA) pairs from given documents, which serve as training data for further refinement.
   
2.  Autonomou s Self-Verificatio n: The model evaluates the correctness of its generated answers, forming a feedback loop that drives continuous improvement.

3.  GRPO Reinforcem ent Learning: Group Relative Po licy Optimizatio n (GR PO) is implemented to fine-tune the model's ability to conduct effective research, searching, and reasoning.

4.  Semantic Search: The system performs semantic search across a document corpus to retrieve relevant information, supporting the model’s ability for fact-based reasoning.

5.  Fully Local Pipeline: All operations—question generation, search execution, embedding generation, and RL—are conducted locally, ensuring privacy and accessibility.

## 💻 How to use  
To get started with AutoDid act, follow these steps:

### Installation  
Install dependencies using pip:  
```bash  
pip install --no-cache-dir -r requir ements.txt  
```

#### Data Generation & Tr ain ing  
Generate QA pairs along with embeddings for the documents:  
```
python generat e_data.py  
``

Run the training pipeline using Jupyter Notebook:  
`aut odidact .ipynb`

### Customizing the dataset  
Replace the default Apollo  1 3 mission re port (`data/mis sion_report.md `) with your custom markdown file, then rerun:  
 ```bash  
 python generate_data .py  
 ```

This creates new QA pairs based on the updated dataset and builds a searchable index.

## ⚙️ Citation  
No citation information or BibTeX entry was provided in the repository. Users should refer to the referenced codebase ([Unslo th's Efficient Grpo code]( http:// unsloh t.ai /blog/r1-r easoning )) for potential citations.