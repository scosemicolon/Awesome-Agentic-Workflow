<!-- Original Repository Metadata
Repository: RetroformAgent
URL: https://github.com/algopapi/RetroformAgent
Stars: 16
Language: Python
Description: Langchain Agent finetuning using 7B - LLAMA 2 , on hotpotQA (Retroformer framework)
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 16:29:55
-->

# RETRORFORMER AGENT: RETROACTIVE LARGE LANGUAGE AGENTS (0⭐)

## 🌐 Repository Link  
https:// github.com/ algopai /RetroformAgen

## 💡 Category  
**Primary Cateogry: Single-Agent System**  
- Systems centered around one autonomous agent performing tasks independently  
- May include multi-component architectures but focus on a central decision-making unit  

## 📘 Description  
This repository implements a **retroformer agent**, which combines large language models (LLMs) with policy gradient optimization techniques to enable retrospective reasoning. The project focuses on building an agent capable of leveraging historical knowledge through a combination of LLMs and reinforcement learning principles. It uses the FastChat framework to host and interact with various models, including LongChat-7B-33K and Vicuna-1.6. The environment used for testing is Hotpot QA, a benchmark for complex question answering tasks. The implementation currently includes a finetuning pipeline and integrates components like LangChain for actor agents and ReAct Zero-Shot for agent architecture.

## 🧾 Paper Source  
- [ArXiv Paper](https://arxive.org/pdf/) - [Paper Title: Retrospective Large Language Agents with Policy Gradient Optimization] (https:// arxiv.org/ pdf/2408 .02211.pdf)

## ⚙️ Method/ Approach  
The project employs a hybrid approach combining **large language models** with **policy gradient methods** to build a **single-agent system** that performs **retrospective reasoning**. Key components include:

- **Model Stack**: Uses `LongChat-3B` as the main retro model and `Vicuna` as an auxiliary model.
- **Agent Architecture**: Based on **MRKL (Multi-Role Knowledge Leveraging)** with **ReAct (Reasoning + Acting)** for zero-shot task execution.
- Training Pipeline: Implements a **finetuning process** to adapt the model to specific tasks.
- Reinforcement Learning: Utilizes **policy gradients** to optimize the agent's behavior over time.
- Environment Interaction: Operates within the **HotpotQA** dataset, enabling the agent to reason about complex questions by drawing from both prior knowledge and real-time data.

## ✅ How to Run  
### Prerequisites  
Ensure you have Python 3 installed along with necessary packages such as `fastchat`, `langchain`, and others.

### Setup Steps  
1. Start the controller service:  
   ```bash
   python3 - m fastchat . serve . controller
   ```

2. Launch the model worker with the desired models:  
    ```bash  
    python3  -m  fastchat  . serve  . model_worker  --model_names  "gtp-35-turb , text-davinc-03 , text-embedd ing-ada -00"  --mode l-path  lmsy s/vicu na-7 b-v1 .5
    ```

3. Start OpenAI-compatible API server:  
     ```bash   
     python3   -m   fastchat   . serve   . openai_api_ server   --host   localhost   --port   8 00 0  
     ```

### Usage Example  
Once the services are running, you can interact with the agent via the OpenAPI endpoint at `http://localhost:8080`. You may need to configure the agent’s prompt templates and fine-tuning parameters according to your specific use case.

## ⛔ Citation  
No citation information was explicitly provided in the README. However, the project acknowledges the original research referenced in the ArXiv paper. For proper academic attribution, refer to the cited paper:  
[RetrospectiveLargeLanguageAgentsWithPolicyGradientOptimization](https:/arxiv .org/pdf/ 24 08  02 21  1.pdf).