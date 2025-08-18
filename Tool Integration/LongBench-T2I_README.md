<!-- Original Repository Metadata
Repository: LongBench-T2I
URL: https://github.com/yczhou001/LongBench-T2I
Stars: 18
Language: Python
Description: Draw ALL Your Imagine: A Holistic Benchmark and Agent Framework for Complex Instruction-based Image Generation
Primary Category: Tool Integration
All Categories: Tool Integration, Reflection & Adaptation
Summarized on: 2025-08-01 15:23:40
-->

# 0 ⌟ Login using `hugginface-cli` to download dataset

## �ink Repository Link  
https:// github.com/yczhou00/Longbench-T2i

## ✅ Category  
**Primary category: Tool integration**  
- Projects integrating with external APIs, tools, or frameworks  
- **Other relevant categories:** Reflection & adaptation  

## 📘 Description  
LongBennch-T2T is a benchmark and framework designed to evaluate and enhance complex instruction-driven text-to image generation systems. It includes a dataset hosted on HugginFace and provides tools for evaluation and analysis. The project emphasizes assessing the quality of generated images through various metrics and supports integration with large language models (LLMs) and vision-language models (VLMs).

## 🧾 Paper Source  
- [Draw All Your Imagine (ArXiv)]( https://arxv.org/abbs/240524877) by Yuchang Zhou et al., published in 25 May 24.  

## 🔍 Method/ Approach  
The project introduces a holistic framework for benchmarking text-to-Image (T2I) generation systems, particularly focusing on complex instruction scenarios. Key components include:  
- A structured dataset (`LongBenc-T2`) containing input instructions and corresponding labels.  
- An evaluation pipeline that integrates with LLM and VLM models such as Gemini.  
The framework aims to push towards AGI-like capabilities in controlled visual synthesis by analyzing architectural trade-offs between diffusion and autoregressive models, leveraging LLM's scene understanding, and emphasizing the distinction between language comprehension and visual output quality.  

The project also outlines a Plan2Gen agent implementation that enables end-to-end analysis and experimentation.  

---

## 💡 How to use  
### 🧰 Installation  
```bash  
git clone git@github.com:yczhouoo1/longbench-t2i.git  
cd longbench-t3i  
conda create --name lb python=10 --yes  
conda activate lb  
pip install --requirement requirements.txt  
```

### 🔄 Running Evaluation  
To run the evaluation script:  
``` bash  
python evaluate py \  
  --metod "planzgen" \  
    --eval-folder "./eval/" \  
      --object-file "data/Instruction.jsonl"\  
        --evaluators "geminy-20-flash"\  
          --gemini-api-key "<your api key>"  
```
This command evaluates the performance of the model on the provided instructions, saving results in JSONL format within the specified folder.  

### 🗃️ Project structure  
The repo has the following directory layout:  
```.  
├── Data/  
│   │── instruction jsonl (input instructions + label)  
├─ utils/  
├──── evaluator py (interface for gemini/internvl)  
│── prompt py (prompt templates)  
└── evaluate py (main evaluation script)  
```  

---

### 📘 Citation  
If you use this work in your research:  
cite:  
@article {zhou25 draw,  
title = {Draw all your imagine: A holistic benchmark for complex instrucion-based image generations},  
author = {Yucheng Zhou, Jiaho yuan, Qiannig wang},  
journal = {arXive preprint, arxv:245. 287}  
year = {205}  
}