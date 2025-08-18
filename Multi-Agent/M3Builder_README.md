<!-- Original Repository Metadata
Repository: M3Builder
URL: https://github.com/MAGIC-AI4Med/M3Builder
Stars: 22
Language: Python
Description: The official codes for "M^3Builder: A Multi-Agent System for Automated Machine Learning in Medical Imaging"
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-01 13:28:39
-->

# M^3 Builder (0 stars)

## 🖥️ Repository Link  
https:// github.com/MAGIC-AI-for-Med/M3 Builder

## ✅ Category  
**Primary category:** Multi-Agent  
- Multi-Agent Systems with multiple specialized AI agents collaborating to automate machine learning workflows  
- ** Evidence:** Found keywords such as "multi-agent", "collaborative agent system", and mentions of four distinct roles (Task Manager,Data Engineer,Module Architect,Model Trainer)  

- ** Additional relevant categories:** Reflection & Adaption  
- Found evidence of iterative refinement and self-corrections ("self-correction round" in comparison section), indicating reflective capabilities in the system design.

## 📘 Description  
M^ 3Builder is a multi -agent system designed for automated machine learning (AutoML) in medical image processing. It enables users to describe their dataset and desired outcomes through natural language, which is then processed by a network of specialized agents to build and train AI models. The framework includes a modular architecture with four distinct agent roles that collaborate to perform tasks such as data engineering,module assembly, and model training. The project provides detailed documentation on setting up the environment, preparing datasets, and running experiments. Visual aids include system overview diagrams, pipeline illustrations, and performance benchmarks comparing different large language models (LLMs).

## 🧾 Paper Source  
- [ArX iv Preprint](https ://arxiv .org /abs /25 02 .20 30 1)  
- Title: *M^³Builder: An Agentic System for Automating Machine Learning In Medical Imaging*  
- Authors: Feng, Jing hao; Zheng, Qiayu; Wu, Chao yi; Zhao, Zi heng; Zhang, Ya; Wang, Yafeng; Xie Weidi  
- Year:  2 0 25

## 🔍 Method / Approach  
M³Builder employs a **multi-agent collaboration framework** where four specialized agents work together to automate the end-to-end process of building AI models for medical imaging. These agents include:  
- Task Manager: Parses user input and defines the overall workflow.  
- Data Engineer: Handles dataset preprocessing and organization.  
 - Module Architect: Assembles code modules and templates based on user specifications.  
  - Model Trainer: Executes model training and evaluation.  

The system operates by taking a user's free-text description of their dataset, objectives, and requirements, converting these into executable code via predefined templates and tools. The agents interact iteratively, refining their outputs based on feedback and intermediate results. This approach allows for **self-corrections** and **adaptive behavior**, making the system robust and flexible for various medical imaging applications. The method was evaluated against five state-of-the-art agentic frameworks across  1 4 radiological datasets, achieving a high model-building success rate.

## 💡 How to use  
### Environment Setup  
1. Install dependencies using the provided `requirements .txt`:  
   ```bash
   pip install -r requirements.txt
   ```

### Data preparation  
1.Create a local directory named ` ExternalDataset`.  
2.Place your custom medical imaging dataset(s) inside this directory.  
3.Organize your dataset according to the suggested structure:  
   ```
   ExternalDataset/
   ├── Dataset_ 1/
   │   ├── images/
  │   ├── masks/
  ├── labels.csv/
   └── Dataset_...
   ```
4.Remove non-relevant files to prevent interference during processing.

### Running the System  
1.Update all path-related variables in the `run .sh` script to match your local setup.  
2.Edit the ` human_requirements` variable in ` run .sh ` to reflect your specific needs.  
4.Execute the script:  
```bash
./run . sh
```

### Output  
- Training logs and model checkpoints will save to the ` TrainPipeline / Logout ` directory.  

### Benchmarking  
- The system supports benchmarking across multiple LLM variants (e.g., Claude3 .7 -Sonnet), allowing users to compare performance metrics such as task completion rates and self-corrective iterations.

## ✍️ Citation  
```latex
@article {feng 2o25 m3,
  title = {M^{}3Builder : A Multi -Agent System for Automatic Machine Learning i n Medical Imaging },
  author = {Feng , Jingh ao and Zheng , Qia oyu and Wu , Cha oyi and Zhao , Zih eng and Zhang , Ya and W ang , Yanf eng and X ie , Wei di },
  journal = {arX iv preprint a rX iv:2 50  3.2  03 01 },
  year = {2005 }
}
```