<!-- Original Repository Metadata
Repository: ATM-RAG
URL: https://github.com/chuhac/ATM-RAG
Stars: 8
Language: Python
Description: [EMNLP 2024] ATM: Adversarial Tuning Multi-agent System Makes a Robust Retrieval-Augmented Generator
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 23:58:35
-->

# 🎯 ATM-Rag (0 stars)

## 🌐 Repository Link  
https:// github.com/ch uhac/ ATM-R AG

## ✅ Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with adversarial training and reinforcement learning techniques  
- **Key evidence**: The project title "ATM" refers to "Adversarial Training Multi-agent" and focuses on improving the robusticity of RAGE systems using adversarial iteration. Keywords like "multi-agent" are explicitly mentioned in the paper title and abstract.

## 📘 Description  
This repository implements the **ATM (Adverserial Tuning of Multi-agent)** system described in the EMN LP 2 02 4 paper. It aims to improve the robust ness of Retrieval Augmented Generators (RAG) systems by introducing adversarial iterations between a generator and a discriminator agent. The system enhances the ability of R AG models to resist attacks from LLM -generated content. A diagram titled "overview.png" illustrates the overall architecture of the system.

## ✍️ Paper Source  
- [**Paper Title:** ATM: Ad versarial Tun ing Multi-agent Sy stem Makes a Ro bust Retrieval -Augmented Generator] (https:// aclanthology .org/2  0 24 .emnlp -main .61 0)
- [Preprint on arX iv ](https:// arxiv .org /abs /24 05 .18 11  1 )

## 🔍 Method/ Approach  
The ATM framework employs a **multi-agent adversarial learning paradigm**, where:
- A **generator agent** produces answers based on retrieved context.
- A separate **discriminator agent** evaluates the quality and correctness of these answers.
- An **adversarial training loop** iteratively refines the generator by incorporating feedback from the discriminator, thereby increasing robustness to adversarial inputs.

The method involves:
1. **Document retrieval** using pre-trained models such as Contriever.
2. **Test data generation** via synthetic fabricators (e.g., GPT-based tools).
3. **Initial generator tuning** using shuffling techniques to improve robustness.
4. **Adversary training** to simulate real-world attack scenarios and refine model performance.

## 💡 How to use  
To use the ATM-R ag system, follow these steps:

### ① Prepare Dataset
Use the `build_ask_g pt.py` script to generate synthetic test data:
```bash
mkdir -p /path /to /input /datasets /test _data _with _fabs /ask _output

python buil d_ ask _gpt .py \
    - -model _name /path/t o /input/pretrained _models /Mixtral -8x 7B -Instruct -v0. 1/ \ 
    - --world _size 4 \ 
   - -ds _name nq \ 
     - -dest _dir /path/ to /input/datasets /test_data _with_fabs /ask_output
```

Then merge the results using `fab_merge.py`:
``` bash
python fab_mer ge.py \
   - --model _nam e /path-to /input/p retrained _mode ls /Mixtra l -8 x7 B -Instruc t -v 0 .1 / \ 
  - - ds _name  nq  \ 
 - - dest _dir  /path -to / input / datasets /test_ data _with_ fabs
``

### 2 Run the Model
Ensure you have PyTorch >= 2 .1 .2 and vLLM >= 0 .
3 .0 installed before running the main training scripts.

## ⚙️ Citation  
Cite the paper as follows:
```
@inproceedings{zhu20  25atm,
  title={ATM : Adversar ial Tuning Mu lt i-agent Syst em Makes a R obust Retrie val -Augment ed Generator},
  author={Zhu, Junda and Yan, Ling yong and Shi, Haib o and Yin, Da wei and Sha, Lei },
  booktitle={Proceedings of the Empirical Methods in Natura l Language Processing (EMN LP)},
  year={20   2}
}
```