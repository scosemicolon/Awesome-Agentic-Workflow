<!-- Original Repository Metadata
Repository: ECRECer
URL: https://github.com/kingstdio/ECRECer
Stars: 20
Language: Jupyter Notebook
Description: Dual-core Multi-agent Learning Framework For EC Number Prediction
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Multi-Agent
Summarized on: 2025-08-01 14:14:59
-->

# D MLF: enzyme commission number predicting and benchmarking with multi-agent dual-core learning (0 stars)

## 🌐 Repository Link  
https:// github.com/ kingstdio / ECRE C er  

## 🧩 Category  
**Primary category: Machine Learning**  
- Systems that utilize machine learning techniques for predictive modeling  
- ** Evidence:** Found keywords related to machine learning models such as XGBoost, sklearn, and benchmark training/test procedures  
- Additional relevant categories: Multi-Agent, Natural Language Processing (NLP), Bioinformatics  

## ✍️ Description  
The project implements a tool called ECRE_Cer for predicting Enzymatic Commission Numbers (EC numbers) using a multi-agent learning framework. It includes both a web service interface and a command-line interface for offline predictions. The repository provides detailed notebooks for preprocessing datasets, performing task-specific benchmarks, and evaluating model performance. The system is designed for bioinformatics applications, particularly in enzyme classification and functional annotation.

## 📘 Paper Source  
Shi, Zhen k un, et al. "ECREC er: Enz yme Commission Number Recommendat ion and Benchmark ing based on Mult i-agent Dual-Core Learnin g." arX iv preprint, arXi v:2 2 02 .03 63 2 (2  0 22 ).  

## 🔍 Method/ Approach  
The method employs a **multi-agent dual core learning** framework to predict enzyme commission numbers (ECNs). This involves multiple agents working collaboratively to improve prediction accuracy through iterative learning processes. Key components include:  
- Data preprocessing using Jupyter notebooks  
- Task-specific benchmarking across three tasks:  
  1. Enzym e vs. Non-enzyme prediction  
 2. Polyfunctional enzyme prediction  
3. EC number prediction  
- Training and testing pipelines using `benchmark_train.py`, `benchmark_test.py`, and `benchmark_evaluation.py`  
- A production script (`production.py`) for batch processing FASTA files into TSV outputs  

## 💡 How to use  
### Installation  
1. Clone the repository  
2. Create a Conda environment from the provided YAML file:  
   ```bash
   conda environmen t create - f env.yaml  
   ```

### Setup  
1 Download and prepare dataset using:  
    ```bash  
    ./prepare_task_data_set.ipyn b  
    ```

## Usage  
### Task Execution  
Run individual notebook files for specific tasks:  

- Task  2 : `./tasks/tas k1.ip yn b`  
  - Enzymes vs. non-enzymes prediction  
   
- Task   2   : ` ./tas ks/task2.i py nb`  
   - Polyfunctional enzymes prediction  

- Tas k 3 : ` /tasks/task 3.ip ynb`  
    - EC number pred iction  

### Training & Testing  
Use these scripts for full pipeline execution:  
```bash  
python benchm ark_train.py  
python benchmark_ test.py  
pyth on benchmark_e valuation.py  
```

### Production Mode  
For batch prediction:  
```
python production.p y -i <input_fasta_fil e> -o <output_tsv_f ile> -mod e [p| r] -t opk  5  
`` `
Where:  
`-mode p`: Predict mode  
` -mode r`: Re-evaluate mode  
 `-topk`: Top K predictions to return  

## ⚙️ Citation  
No citation information was explicitly provided in the repository. However, the paper reference is:  
> Shi Z., et al., “ECRECER: Enzy me Commission Number Recomm endation and Benchma rking based on Muli-agent Dual-Cor e Learning,” arX  iv:20  8.0 36 32 ( 2 )  

--- 

Let me know if you'd like further assistance with analyzing additional repositories!