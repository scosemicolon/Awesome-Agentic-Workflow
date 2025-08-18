<!-- Original Repository Metadata
Repository: Agentic-RAG-R1
URL: https://github.com/jiangxinke/Agentic-RAG-R1
Stars: 272
Language: Python
Description: Agentic RAG R1 Framework via Reinforcement Learning
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Reflection & Adaptation, Autonomous
Summarized on: 2025-07-31 23:58:11
-->

# 🦾 Agentic-R1 Agent: Enhancing Agentic Reasoning via Reinforced Retrieval Augmentation 🚶‍♂️ (0⭐)

## 🌐 Repository Link  
https:// github.com/ji angxin ke/Ag entic-RAG -R1  

## 🧩 Category  
**Primary Cate gory: Planning and Reasoning**  
- Systems designed to enhance planning, logical reasoning, decision-making, and autonomous behavior  
- **Evi dence**: Keywords such as *reasoning*, *strategy*, *agent memory stack*, *reinforcement learning*  
- Additional relevant categories:  
  - **Reflection & Adaptatio n**: The system includes backtracking and iterative refinement mechanisms  
  − **Autonomous**: The model autonomously decides when and how much to retrieve and reason  

## ✍️ Description  
Agentic_RAG-R₁ is an **open-source framework** that enhances **Agential Retrieval-Augmented Generation** (R AG) systems by integrating **autonomous reasoning**, **retrieval strategies**, and **reinforce ment learning** (specifically GRPO). It enables a base LLM to perform complex tasks like planning, retrieving, reasoning over external knowledge sources, and generating responses. The project includes architectural diagrams, training strategies, rollout generation processes, and experimental results on datasets like MedQA. Visuals include screenshots of performance metrics and architecture flowcharts.

## 📘 Paper Source  
No paper or academic reference was explicitly cited in the README. However, the project draws inspiration from **DeepSeek-R₁** and uses **GRPO (Generali zed Relevance Pol icy Optimizat ion)**, suggesting potential connections to related research.

## 🔧 Method / Approach  
The project employs a **multi-step reasoning architecture** inspired by **TC-RAG**, featuring an **agent memory** stack that manages the entire deliberation process. Key components include:

- ✅ **Reasoning**: Core component where the model performs logical deduction.
- ✍ **Backtracking**: Allows correction of previous decisions during reasoning.
- 📜 **Tool Observation**: Retrieves information from external sources like Wikipedia or knowledge graphs.
- ⚙️ **Reinforcement Learning (GRPO)**: Used to optimize the agent’s reasoning path and retrieval choices, improving both search efficiency and final output quality.

The system is trained using **GR PO**, a policy optimization method that reinforces the agent to choose better reasoning paths and retrieval strategies, thereby enhancing search depth, accuracy, and overall response quality.

## 💡 How to Install & Use  
### 🛢️ Installation Steps  
1. Create and activate a Conda environment:  
   ```bash
   conda create -name Agentic_R1 python= 3. 11
   ```
2. Activate the environment and install dependencies:  
    ```bash  
    conda activate Agent ic_R1  
    pip install - r requirements.txt  
    ```

### 📂 Folder Structure Overview  
- `ArtSearch`: Integration with a search tool for external knowledge retrieval.  
- `/checkpoints`: Stores model weights and checkpoints.  
− `/examples`: Contains sample use cases.  
– `/experiments`: Includes training and evaluation scripts.  
— `/script`: Scripts for running training, evaluation, and server deployment.  
+ `/service`: Chat client/server for interaction with the deployed model.  
× `/src`: Core implementation including configuration, data handling, and model definitions.

### 🚫 Optional Setup (Search Engine)  
To enable external knowledge lookup, integrate the **ArtSearch** tool:  
- Clone the [Artsearch repo](https:/ /github.com/Artess ay/ArtSe arch)  
- Follow its documentation to deploy the search backend locally.

### 🔁 Quick Start Commands  
#### Training  
```bash  
python train.py --config configs/training.yaml  
```

#### Inference  
``` bash  
python inference.py --input "Your query here"  
```
Or interact with the chat interface:  
```python  
from service.chat_client import ChatClient  
client = ChatClient()  
response = client.query("What is the capital of France?")  
print(response)  
```.

## 🎓 Citation  
No direct citation or BibTeX entry was provided in the repository. Users are encouraged to cite the foundational works referenced, such as **Deepseek-R₁**, **GRPo**, and related **RAG** literature. For formal citations, please refer to the original research papers associated with these methods.