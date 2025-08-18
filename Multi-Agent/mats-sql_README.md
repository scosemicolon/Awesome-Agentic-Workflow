<!-- Original Repository Metadata
Repository: mats-sql
URL: https://github.com/thanhdath/mats-sql
Stars: 13
Language: Python
Description: MATS: A Multi-agent Text2SQL Framework using Small Language Models and Execution Feedback
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning
Summarized on: 2025-08-01 18:28:59
-->

# mats_sql (0⭐)

## 🌐 Repository Link  
https:// github.com/thanhdat/mats_sql

## ✅ Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple specialized AI agents collaborating to solve tasks  
- **evidence**: Found keyword: `multi-agent`  

- **additional relevant categories:** Planning & reasoning  
- Evidence: The framework includes planning and validation agents that reason about SQL queries and their correctness  

## 📘 Description  
MATS (Multi-Agent Text-to-SQL) is a framework designed to generate accurate SQL queries from natural language by leveraging a team of specialized AI-based agents. These agents include a schema insight module, a planner, a validator, a fix agent for error correction, and a selection agent for final query choice. The framework integrates techniques from existing projects like CodeS for schema filtering and alignment-handbook for fine-tuned training methods such as ORPO (Optimizing Reward via Policy Optimization). The system aims to enhance query accuracy through iterative refinement and execution-based feedback.

## 🧾 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.

## 🔍 Method / Approach  
Mats utilizes a **multi-agent architecture** where different agents perform specific roles in the text-to-SQl pipeline:

1. **Schema Insight Agent**: Understands database schemas and provides context for query generation.
2. **Planner**: Generates initial SQL queries based on user input.
3. **Validator**: Checks the validity of generated SQL queries against the database schema.
4. **Fix Agent**: Corrects errors identified by the Validator.
5. **Selection Agent**: Selects the best final query among multiple options.

The framework uses **small language models** and incorporates **execution feedback**, allowing the system to refine its output iteratively. Techniques such as **supervised fine-tunning** and **ORPO training** are applied to optimize performance, drawing inspiration from the `alignment-hand-book` and `codes` projects.

## 💡 How to use  
### Setup Environment
Use Conda to create and activate the environment:
```bash
conda envcreate -n Mats -f environments.yml
source activate mats  # Or conda activate mats depending on OS
```
Ensure you have `vllm` installed for serving models efficiently.

### Run Evaluation (on BIRD)
Serve the models using VLLm:
``` bash
CUDA_VISIBLE_DEVICE=0 \
vllmserve thanhdathom/llam-3bbird-planners --host=0.1.1 --port=8083 --type=bfloat1 --max_model_len=4000 \
--disable_log_requests --serving_name=planner --gpu_memory_utilization=03 \
--enable_prefix_caching

# Repeat similar commands for validator, fixed, and selector models
````

Then execute the evaluation script:
``` shell
eval_file="data/evaluate/bird_eval.json"
rm "$eval_file"

PYTHONPATH= . python evaluate end2end py \
    --input_file "data/schema_insights_bird_dev_text_to_sql.json" \
    "--output_file" "$eval_files" \
   --model-name "llama" --mode "test" --n_returns 1 --temperature=1. --api host=http://localhost/8030 \
   n_processes=16 

python compute acc.py --prediction_file "$evalfile"
```

### Run on Spider
Similar steps apply, but with spider-specific model names and input files.

### Training Agents
For training, refer to the `alignments-handbook` repository. The project modifies the original for supervised fine tuning and ORPo training specifically on the **completion phase**. Configuration files can be found within the `recipes` directory of the handbook repo.

## ✍️ Citation  
No citation information was provided in the repository.