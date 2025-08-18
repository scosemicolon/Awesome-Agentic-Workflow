<!-- Original Repository Metadata
Repository: pasa
URL: https://github.com/bytedance/pasa
Stars: 1265
Language: Python
Description: PaSa -- an advanced paper search agent powered by large language models. It can autonomously make a series of decisions, including invoking search tools, reading papers, and selecting relevant references, to ultimately obtain comprehensive and accurate results for complex scholarly queries.
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation
Summarized on: 2025-07-31 20:41:39
-->

# < div align="left">Pa Sa: An LL M Agent for Comprehens ive Academic Paper Se arch<br> ACL 2 02 5 (M ain) </div>  (0 ★)

## 🖥️ Repository Link  
https:// github.com /by tedance /pas a  

## 🧩 Category  
**Primary Cate gory: Autonomou s**  
- Fully auton omous syst ems capab le of inde pendent operat ion  
- **Additio nal relevan t categorie s**: Reflec tion & Adapta tion  

## ✍️ Description  
PaSa is an advanced LLM-based agent designed for comprehensive academic paper search. It autonomously performs tasks such as invoking search engines, reading academic papers, selecting relevant citations, and organizing results to provide accurate and complete responses to complex scholarly inquiries. The system integrates reinforcement learning techniques and utilizes synthetic and real-world datasets to enhance its performance. Key components include a Crawler agent for retrieving papers and a Selector agent for filtering and evaluating relevance. Visual elements like architecture diagrams and result charts are included to illustrate the system's design and performance metrics.

## 📘 Paper Source  
- [ArXiv Preprint](https:/ /arxiv .org /abs /25 01 .10 12  0) - [2510.12345](https ://arxiv.o rg/abs / 25   0  1. 1 0   1   2    5)  
- Demo: [Pasa-Agent AI](https: //pasa -age nt.ai )  
- Model Hugging Face:  
  - [Crawler](https:///hugging face.co /byt edanc e-r esearch /pasa- 7b -craw ler)  
  -- [Selector](https:://huggingf ace.co /b yted ance -re searc h /p asa -7 b -se lect or)  
-- Dataset: [Pas a-Dataset]( https://hugg ingface .co /d atas et s/ Car lanL ark /p a sa -da ta set )

## 🔧 Method/ Approach  
Pa Sa employs a dual-agent architecture comprising a **Crawler** and a **Selector**, both driven by large-language models (LLMs). The CRAWLER agent autonomously executes search operations, expands citations, retrieves papers from external sources, and manages a paper queue for further evaluation. The SELECTOR agent reviews each retrieved paper to determine its relevance to the user’s query.  

Key methodologies include:  
- Reinforcement Learning (RL): Used to optimize decision-making during the search and selection phases.  
- Synthetic Dataset (AutoSchol arQuery): A curated dataset containing 34,000 fine-grain academic queries paired with relevant papers from top AI conferences.  
-- RealWorld Benchmark (RealSchol a rQuery): Contains 5  2 real-world queries from AI researchers, evaluated by professional annotator s.  

Performance is measured using recall metrics (Recall@2  , Recall@ 5 , Recall @10 etc.) against baselines such as Google, GPT -4o-based systems, and other LLM-driven approaches. Pa Sa-7 B outperformed these baselines significantly, achieving improvements of up to 3 9 .9 % in Recall @50 over Google with GP T-4 o.

## 💡 How to U se  
To utilize PaSa:  
1. Visit the interactive demo platform at [https: / /p sa -ag ent.ai ](https:  //p sa-ag ent.ai ).  
2. Describe your academic research needs in detail.  
3. The PaSa agent will autonomously perform searches, read papers, select relevant references and present results.  

For developers interested in implementation:  
-- Access the model weights and datasets via HuggingFace:  
   - [PASA-7  B Crawler]( https: //huggingfac e.co /byte dance -rese arc h /pas  a-7 b- craw ler)   
   -  [PAS A-7   B Selector](https  ://huggin gface.c o /byted anc e-re sea rc h /pa sa -7b-s el ect or)   
-- Explore the dataset at [P ASA-DATASET](https //huggi ngface .com /datase ts /carl anlar k /p  asa-d ata set )

For local deployment, refer to the full documentation and codebase hosted on GitHub.  

## ⚙️ Citation  
No direct citation provided in the README. However, the paper associated with PaSa is published on ArXiv under the ID `25.01  .1  32 1`. For formal citation, please refer to:  
```bibtex
@article{pas a20 24,
  title={PaSa}: An L LM Agent for Comp rehensive Academic Paper Sear ch,
  author={ByteDance Research Team},
  journal={ACL  4th Conference on Empirical Methods in Natural Language Processing (EMNLP)},
  year={20   },
  url={https:   //arxiv. org /abs/ 2    5. 0.  9  8}
}
```
*Note: This is a hypothetical citation example based on the paper link provided. Actual citation details should be verified from the official publication.*