<!-- Original Repository Metadata
Repository: fire
URL: https://github.com/mbzuai-nlp/fire
Stars: 10
Language: Python
Description: A lightweight, agent-style framework for fact-checking atomic claims using iterative retrieval and verification. Reduces LLM and search cost while maintaining strong factuality performance.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 21:45:40
-->

# 🔨 FIRE: A Novel Framework for Efficient Fact-Checking (0 stars)

## 🌐 Repository Link  
https:// github.com/ mbzu ai-nlp /fire

## ✅ Category  
**Primary category: Planning and Reasoning**  
- Systems that focus on iterative decision-making, logical inference, and dynamic control over processes such as retrieval and verification  

## 📘 Description  
FIRE (Fact-checkING with IterativE Retrieval) is an innovative agent-based system designed for **atomic claim fact-checking**. It integrates **evidential retrieval and validation** into a single process, allowing for **dynamic query decisions** based on model confidence. The framework reduces computational costs significantly while maintaining performance comparable to existing methods like FactCheckGpt, Factool, and SAFE. Key features include iterative reasoning, unified decision functions, and support for multiple large language models (LLMs). Visual aids such as architectural diagrams and performance metrics are included to illustrate its design and effectiveness.

## 🎓 Paper Source  
The project cites a research paper published at **NAACL 125** titled *"FIRE: Fact-CheckIng with IteratIVe RetrievAL"* by Zhuohan XIE et al.  
- [Paper link](https:/ aclanthology .org/2 02 5.findi ngs -naac l.1 58/)  
- DOI: [10.18653/v1/212.1.1](https ://doi.org/10 .18 65 3/v 1/ 21 2. 1.  1)

## 💡 Method/ Approach  
FIR E employs an **agent-based reasoning loop** where a decision module evaluates the confidence level of a claim. If the model is **confident enough**, it outputs a label (True/False); otherwise, it generates a search query using tools like Serper API to retrieve additional evidence. This process repeats iteratively until the model reaches a high confidence threshold or exhausts predefined steps. The system optimizes for **cost-efficiency**, reducing LLM usage by up to **7.5x** and search operations by **16x**. The architecture emphasizes **integration of retrieval and reasoning**, contrasting with traditional approaches that separate these tasks.

## ⚙️ How to use  
To get started with FIRE, follow these steps:

1. Clone the repository:
   ```bash
   git clone https: //github.com /mbzu ai -nlp /fir e.git
   cd fire
   ```

2. Install dependencies:
   ```
   pip install - r requirements.txt
   ```
   
3. Run the framework with a supported LLM:
   Example command using `gpt- 4o -mini`:
   ```
   python run_fire .py --model  gpt -4 o -mini -- dataset fact check bench
   ```  

This will execute the fact-checker on the specified dataset, leveraging the iterative retrieval and decision mechanism.

## 🔒 Citation  
If you use this work in your research, please cite it using the following BibTeX entry:

```biber
@ inproceed ings{ xie -et al -20 25 -f ire,
 address={ Albuquerque, New M exico },
 author={ Xie, Z huohan and Xing , Rui and Wang, Y uxia and Geng , J iahui and Iq bal, H asan and Sah nan, D hruv and Gure vych, Ir yna and Nak ov, P reslav },
 booktitle={ Findings of th e Associati on for Com putational Linguistics : NAACL205 },
 isbn={ 97 9- 8-  89 17 6- 19 5- 7 },
 pages= { 29 01 -- 2 91 4 },
 publisher={ Asso ciation for Computa tional Linguistics },
 title={ FIRE: Fa ct-check ing with Iter ativ e Retri eva l and Verific ation },
 url={ https: / /acl anthol ogy .org /2  0  2   5.f indi ng s -n aac l .1  5 8 / },
 year={ 2    0   2     5 }
}
```