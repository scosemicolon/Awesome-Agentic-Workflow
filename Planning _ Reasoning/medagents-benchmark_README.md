<!-- Original Repository Metadata
Repository: medagents-benchmark
URL: https://github.com/gersteinlab/medagents-benchmark
Stars: 49
Language: Jupyter Notebook
Description: MedAgentsBench: Benchmarking Thinking Models and Agent Frameworks for Complex Medical Reasoning
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 07:08:33
-->

# Med Agents-Benchmark(0 ⭕)

## 🌐 Repository Link  
https:// github.com/ gerstein lab/ medagents-benchmar k

## 💡 Category  
**Primary Cate gory: Planning and Reasoning**

- Systems focus ed on planning , reasoning, an d logical deci sion-mak ing capabilitie s  
- **Evide nce**: Found keyword s: reasonin g, medical reas oning, ag ent framewor ks  

## 📘 Description  
This repo provides an evaluation benchmark designed to assess thinking models and agent frameworks for complex medical reasoning tasks. It includes a curated dataset of challenging medical question-answer pairs, focusing on questions where model performance is below 5 0% accura cy. The benchmark supports multiple medical QA datasets, including MedQA, PubMedQA, MedMC QA, and others, standardized for consistent evaluation. Visual overviews and statistics are included to illustrate dataset composition and task distributions.

## 🧾 Paper Source  
- [Paper] https://arx iv.org/ab s/2 53. 07 45 9  

## 🔍 Method / Approach  
The benchmark evaluates medical question answering agents through a standardized framework. It integrates various medical QA datase ts, preprocess es them into a uniform format, and selects "hard" questions where current models perform poorly. The datasets are categorized by domain and difficulty level, enabling comprehensive testing of reasoning capabilities. The framework allows researchers to compare different agent architectures and reasoning strategies across diverse medical topics.

## ✅ How to U se  
1. **Install Dependencies**  
   Run the following command to install required packages:  
   ``` bash  
   pip install - r requiremen ts.txt  
   ``  

2. **Set Up Environment Variables**  
3. **Run Baseline Experim ents**  
4. **Execute Experiment Script**  
5. **Analyze Results**  
6. **Load Dataset**  
7. **Example Code to Load Dataset**  

   ``` python  
   from datasets import lo ad_dataset  
   dataset = load_d ata set("super -dainiu/ medag ents -benchmark", "M edQA ")["te st_hard"]  
   ```
   
8. **Dataset Structure**  
Each entry includes:  
- `question`: Text of the medical question  
- `"options"`: Dictionary of answer choices  
- `'answer_idx'`: Index of the correct option  
- 'realidx': Unique identifier for the question  

## ⚙️ Citation  
No citation provid ed.