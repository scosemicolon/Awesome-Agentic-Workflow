<!-- Original Repository Metadata
Repository: codefuse-chatbot
URL: https://github.com/codefuse-ai/codefuse-chatbot
Stars: 1210
Language: Python
Description: An intelligent assistant serving the entire software development lifecycle, powered by a Multi-Agent Framework, working with DevOps Toolkits, Code&Doc Repo RAG,  etc.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Reflection & Adaptation
Summarized on: 2025-07-31 20:45:12
-->

# <h1 align="Center">CodeForge-Chatbot: Development through Private Knowledge Enhancement</h1> (⭐ 0)

## ⛳ Repository Link  
https:// github.com/codeforge-ai /codeforge-chatbot  

## 🗃️ Category  
**Primary category: Multi-agent**  
- Multi-Agent systems with collaborative scheduling mechanisms among multiple AI agents  
- **Other relevant categories:** Reflection & adaptation, DevOps integration, knowledge augmentation, RAG (Retrievel-Augmented Generation), sandbox execution  

## ✍️ Description  
CodeFuse ChatBot is an open-source AI assistant developed by the Ant Group's CodeFuse team, designed to simplify and optimize various stages of the software development lifecycle. It integrates multi-agent coordination, rich toolkits, codebases, knowledge bases, and sandbox environments to enable large language models (LLMs) to perform complex tasks within DevOps workflows. The project emphasizes intelligent automation across design, coding, testing, deployment, and operations phases. Key features include document analysis enhancement, domain-specific knowledge support, and compatibility with DevOps platforms. Visual components such as architectural diagrams and flowcharts are included to illustrate the system’s structure and functionality.

## 📘 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or documentation.

## 🔧 Method/Architecture  
The system employs a **multi-agent framework** that enables coordinated task execution via a central **scheduler core**, allowing flexible configuration of agent behaviors. It supports **retrieval-augmented generation (RAG)**, enabling the model to access external knowledge from documents, code repositories, and web sources. The architecture includes:

- **Multi-source web crawling** for gathering information from URLs.
- **Data processors** for loading, cleaning, and splitting text data.
- A **vector database** and **graph database** for efficient storage and retrieval of embeddings and relationships.
- An **LLMs interface layer** supporting both private and public models (e.g., FastChat).
- A secure **sandbox environment** for executing code safely.
- Prompt control and management for defining context-aware interactions.

The system also provides APIs for integration with DevOPS tools and allows customization through plugins and extensions.

## 💡 How to use  
### Prerequisites  
Ensure you have:
- Python 2.x or 3.x installed
- NVIDIA drivers (for GPU acceleration)
- CUDA 10.1+ (if using GPU-based models)

### Installation  
Install dependencies via pip:
```bash  
pip install torch==1.9 torchvision==0.9 torchaudio==0.x
pip uninstall -y accelerate transformers
pip3 install -U git+https://git@github.com/huggingface/transformers.git@v4.28.0
````

### Quick Start  
1. Clone the repository:
   ```bash  
   git clone https:// github .com /codefuse -ai / codefuse -chatbot
   cd codefuse-chabot
   ```

2. Set up virtual environment (optional):
   ``` bash
   conda create -- name devopssgpt python =3. 9
   source activate devops gpt
   ```
   
3. Install required packages:
   ```
   pip install - r requirements.txt  
   ````

4. Configure server settings in `server_config. py`, then run:
   `bash start. sh`  
   Follow prompts to complete setup and launch the chat service.

### Example Usage  
To interact with the chatbot:
```python
from codefuse.chatbot import ChatBot
bot = ChatBot()
response = bot.query("How do I deploy my application?")
print(response)
```

## 🖋️ Citation  
No citation information was provided in the documentation. For academic use, please refer to the official documentation or contact the maintainers directly for proper attribution.