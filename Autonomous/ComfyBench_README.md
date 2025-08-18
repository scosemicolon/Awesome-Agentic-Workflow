<!-- Original Repository Metadata
Repository: ComfyBench
URL: https://github.com/xxyQwQ/ComfyBench
Stars: 180
Language: Python
Description: Implementation for the paper "ComfyBench: Benchmarking LLM-based Agents in ComfyUI for Autonomously Designing Collaborative AI Systems".
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 01:01:08
-->

# activate_the_conda_environment (0 stars)

## 📘 Repository Link  
https:// github.com/x xyQw Q / Comfy Bench  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Autonomous systems capableof independentoperation  
- ** Evidence:** Foundkeywords: autonomous, self-designing, collaborativeAI systems  

## ✍️ Description  
Comfy Bench is a benchmark framework designed to evaluate large language model (LLM)-based agents in Comphy UI for autonomously designing collaborative AIsystems. It enables agents to generate workflows that describe collaborativeAI architectures based on task instructions. The evaluation measures performance through pass rate (correct execution) and resolve rate (task completion). A teaser image illustrates the overall concept of the framework.  

## 💡 Paper Source  
- [arX iv Paper](https :// arxiv .org / abs / 24 09 .01 39 2)  
- Project page: [Comfy B ench Project Page](https: // xxy qw q .github .io / Com fy Bench )  

## 🔧 Method / Approach  
Com fy Bench leverages LLM agents to autonomously generate workflows within Comfy UI, a visual programming platform for generative AI. Key components include:  
- Comfy Agent: Generates workflows that represent collaborative AI architectures. These workflows are translated into executable code for LLM comprehension.  
- Workflow Learning: Agents learn from pre-defined workflows stored in the dataset to autonomou sly design new systems.  
Evaluation metrics include: pass rate and resolve rat e, which assess workflow correctness and task fulfillment respectively.  

The framework includes a dataset with 3,20 5 nodes' metadata, 2 0 curriculum-based workflows, and 2,00 tasks for evaluation.  

### 📁 Dataset Structure  
- `document`: Contains metadata for  3 ,20   nodes.  
  - `meta .json`: Node metadata.  
 - `workflow`: Curriculum workflows for learning.  
   - `complete .json`, `sample .json` : Task instructions.  
     - `resource`: Files required for Comfy U I execution.  

 ## 🚨 Prerequisites  
- Install ComfyU I with necessary extensions and models.  
    - Some models must be manually installed via HuggingFace or CloudDrive.  
      - [CloudDrive Link](https:/ / pan.baidu.com / s / 1 z83 -X noH cn Mz6 y0 At2 i_i w ? pwd = 11 2o)  

## ⛵ How toUse  
### Installation Steps  
1. Clone the repository:  
   ```bash  
   git clone https: // github .com / xxy Qw Q/ Comfy B ench  
   cd Comfy Ben ch  
   ```

2. Create and activate a Conda environment:  
    ```bash   
    conda create - n comfybench py thon =3 .12  
    con da activate comf ybench  
    pip install - r requiremen ts .txt  
    ```

3. Configure `config .yaml` with ComfyUIDetails and API keys.  

4. Prepare Comfy UIData:  
  Copy resources from `dataset /benchmark /resource` into ComfyUIServer’s input folder.  

 ### Execution Commands  
To run ComfyA gent:  
```bash  
conda activate com f ybench  

python main .py \  
    --in struction "task -instruction" \  
     --agent _name "comf y" \    
     --save _path "path /to /save /result"  
```

This generates logs and workflows, which are then executed by ComfyIU to produce results.  

#### Evaluation Command Example  
For evaluating ComfyAg ent:  
```
python eval_script.py --agent comfya gent --benchmark_dir dataset/benchmark
```
(Commands may vary depending on the evaluation script structure.)  

## 👥 Citation  
No citationprovided. However, the paper is available at:  
[arXIV Paper]( https:// arxiv.org / abs/ 2309 01234)  

---  
Note: The actual citation details were not explicitly provided in the README, but the paper link is included for reference.