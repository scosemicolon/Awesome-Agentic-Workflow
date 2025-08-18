<!-- Original Repository Metadata
Repository: MIND
URL: https://github.com/destroy-lonely/MIND
Stars: 11
Language: Python
Description: [ACL 2025] The official pytorch implement of "MIND: A Multi-agent Framework for Zero-shot Harmful Meme Detection".
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning
Summarized on: 2025-08-01 20:50:52
-->

# MINT (0 stars)

## 🌐 Repository Link  
https:// github.com/ destroy-lone ly/MIND  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple agents collaborating for tasks like harmful meme detection  
- ** Evidence:** Found keywords such as "multi-agent framework" and "zero-shot harmful meme"  
- Additional relevant categories: **Planning & Reasonning**

## 📘 Description  
This repository implements **MINT**, a multi-agent framework designed for zero-shot harmful memes detection. The framework leverages multiple AI agents to analyze memes by retrieving similar samples, deriving insights, and performing inference using large language models. It includes support for datasets such as FHM (Fake Headlines), HarM (Harmful Memes), and MAMi (Multimodal Adversarial Meme Images). The project is implemented in PyTorch and integrates with external models like LLaVA for vision-language processing.

## 🖋️ Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.

## 🔍 Method/ Approach  
The MIND framework employs a **multi-agent system** where different agents perform specialized roles:  
1. **Similar Sample Retrievals (SSR)**: Retrieves semantically similar memes from the dataset.  
2. **Relevant Insight Derivations (RID)**: Uses large language model (LLaVA) to derive contextual insights from retrieved samples.  
3. **Insight-Augmented Inferencing (IAI)**: Integrates derived insights into the final inference process to detect harmful content more effectively.  

The system relies on pre-trained vision-language models (e.g., `liuhaofan/llama-v1-5-llm`) and requires specific dataset structures for training and evaluation.

## ✅ How to use  
### Installation  
```bash
git clone git@github.com:destroy-lone-ly/MIND .git
cd Mind
conda create --name mind python==3.8 -y  
conda activate mint  
pip install --requirement requirements.txt  
```

### Usage Examples  
#### 1. Retrieve Similar Samples  
``` bash
python SSR .py --datasets Har M FHM MA MI  
```
#### 2. Derive Insights  
``` shell
python RID .py \
-- model_path liuhao tian / llava -v1. 5- 1 3b \  
-- datasets Har M FH M MA MI
`` `
#### 3. Perform Insight-Aug mented Inference  
```shell
python IAA.py \
 --model_path l i u h a o t i a n / l l a v a - v 1 . 5 - 1 - 3 b \  
 --datasets H a r M F H M M A M I
`` `

## ✍️ Citation  
No citation information was provided in the repository.