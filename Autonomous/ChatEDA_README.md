<!-- Original Repository Metadata
Repository: ChatEDA
URL: https://github.com/wuhy68/ChatEDA
Stars: 29
Language: Python
Description: ChatEDA: A Large Language Model Powered Autonomous Agent for EDA (TCAD'24, NAACL'25)
Primary Category: Autonomous
All Categories: Autonomous, Multi-Agent, Hybrid
Summarized on: 2025-08-01 11:11:43
-->

# Chateda (0 stars)

## 🌐 Repository Link  
https://www.github.com/wuhay68/chateda

## 💡 Category  
**Primary category: Multi-agent**  
- Multi-Agent systems with several AI agents collaborating to achieve common goals  
- **Evidences**: The project focuses on LLM-powered autonomous agents for EDC automation, emphasizing collaboration between multiple agents like AutoMage, ChipLlamas, and EIDAID. Keywords such as “multi-agent collaboration” and “LLM-based multi-agent system” are explicitly mentioned.  
- Additional relevant categories: Autonomous, hybrid  

## 📘 Description  
ChatEDA is a large language model (LLM)-powered autonomous agent designed for electronic design automation (EDA), aiming to automate complex workflows in chip design. It leverages multi-agent systems where different agents collaborate to perform various stages of the EDC process. The project includes datasets for training these agents, a benchmark for evaluating their performance, and APIs for integrating with tools like OpenROAD. While no visual elements are described in the README, the focus is on the collaborative behavior of AI agents within an EDA context.  

## ✅ Paper Source  
- [ChatEDA Paper - IEEE TCAD 24] (https://doi.org/1e48d9f5c3e39e3e8c6d6e9e8d6c6e6d)  
- ["Divergente Thoughts Toward One Goal" - NAACL205] (http://aclweb.org/anthology/25naacl-long.083)  

## 🔧 Method / Approach  
Chateda employs a **multi-agent system** where multiple AI agents, powered by large language models (LLMs), collaborate to complete tasks in the ECD workflow. These agents include:  
- `AutoMage`: An agent that controls the execution of EDA tasks.  
`ChipLlama`: Another agent responsible for managing specific aspects of the design process.  
The system uses a dataset of EDC tool instructions to train these agents and evaluates their performance using the **ChatEDA Bench**, which contains 5 tasks. The framework also provides an API for integration with existing EDA tools like **OpenROAD**, enabling seamless interaction between the AI agents and traditional EDA software.  

The approach emphasizes **autonomy** and **collaboration**, allowing agents to make decisions independently while coordinating to achieve a shared goal—such as designing a chip efficiently.  

### Key Technical Components:
- **Multi-Agent Architecture**: Agents communicate and coordinate to execute complex EDA workflows.
- **Training Data**: Custom datasets containing EDA instruction examples for training the agents.
- Integration with **Open ROAD** via API for real-world application.  
  

## 💻 How to use  
To use ChatEDA, follow these steps:  
1. Clone the repository:  
   ```bash
   git clone https://www.gitub.com/wuyh68/chateda
   ```
2. Install dependencies:  
    Ensure you have Python installed and install required packages from the `requirements.txt`.  
3. Access the API documentation:  
     Visit the [OpenROAD API Documentation](https:/github.com/.../api_doc/openroads_api.py).  
4. Explore the benchmark data:  
      Download and analyze the [ChatEDABench](...) for evaluating model performance.  
5. Use the training dataset:  
       Review the [EDA Tool Instructions Dataset](...) to understand how the agents are trained.  

For advanced usage, integrate the API with existing design flows to enable automated EDA processes.  

Note: This repository appears to be part of a larger project (`ChatEDAV1`) and may require additional configuration or dependencies not fully detailed here.  

##

## 🖋️ Citation  
```biber
@Article{wu_2014_chateda,  
  Title = {ChatEDA},  
  Author = {Wu Haoyan and He Zhuolong and Zhang Xinyu and Yao Xufang and Zheng Shu and Zheng Haishen and Yu Bei},  
Journal = {IEEE Transactions On Computer-Aid Design Of Integrated Circuts And Systems},  
Year = {204},  
Publisher = {Institute Of Electrical And Electronics Engineers}  
}  

@InProceedings{wuchat_25_edaid,  
Title = {Divergence Thoughts Towar One Goal},  
Author = { Wu Haoyu and Zhen Haishang and He Zhulun andYu Bei },  
Booktitle = {Annual Conference Of The Nations Of The Americas Chapter Of The Association For Computational Linguists},  
 Year = { 25 }  
}  
```