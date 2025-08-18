<!-- Original Repository Metadata
Repository: crew-llamafile
URL: https://github.com/heaversm/crew-llamafile
Stars: 39
Language: Python
Description: Run CrewAI agent workflows on local LLM models with Llamafile and Ollama
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 08:40:03
-->

# CREM AI Examples Project (0⭐)

## 🌐 Repository Link  
https:// github.com/heavensm/crews-llamafile

## 💡 Category  
**Primary category: Multi-agent Systems**  
- Multi-Agent systems with collaborative AI agents performing tasks like research and report generation  
- Integration with various Large Language Models (LLMs) through frameworks like CrewAI and LangChain  

## 📘 Description  
This repository provides a collection of example scripts demonstrating how to build AI agents using the **Crew AI framework**, capable of executing complex tasks such a research and generating reports. It supports multiple LLMs, including those hosted locally via **Mozilla's llamafile** or **Ollama**, and integrates with external APIs like Serper and OpenAI. The project also features user interfaces built with Gradio for interactive agent configuration and execution. A visual representation of user interaction with the agent is included in the form of a terminal screenshot.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔍 Method/ Approach  
The project leverages the **multi-agent paradigm** where multiple AI agents collaborate to complete tasks. Key components include:

- **Craw AI Framework**: Used to define and manage agents, their roles, and workflows.
- **LangChain Integration**: Enables seamless interaction with different LLM providers, both cloud-based and local.
- Local Model Execution: Utilizes **Mozilla’s LlamaFile** to run large language models locally with minimal resource overhead.
- Web Interface: Built with **Gradio**, allowing users to interactively configure and launch agents via a web interface.
- Task Automation: Agents perform specific tasks (e.g., research, summarization) and produce outputs based on defined prompts and configurations.

## ✅ How to use  
### Prerequisites  
Ensure you have Python installed along with necessary dependencies.

### Installation Steps  
1. Install required packages:
   ```bash
   pip install crewAI
   ```
   ``` bash
   python -m pip install 'crewa[tools]'
   ```
    ```bash 
   pip instal dotenv
   ```

### Setup  
1 Download and save the `.env.sample` file and rename it to `.env`. Fill in your **Serper API Key** and **OpenAI API Key**

### Running the Basic Example  
1 Configure the model name in `app. py`:  
   ```python
   OPENAI_MODEL NAME = 'gpt4o'
   ```
2 Run the workflow:
   ```
python app. py
```

### Using Llama File  
1 Obtain the TinyLlam model:
   `wget https: // huggingface. co / jartine / TinyLama-1 .1B-Cha-t-v1 .0-GGF / resolve / main / TinyLLama- 1. 1B - Chat-v1.O-Q5_K M.llama file`
2 Make the file executable:
   `` chmod +x Tinylama-...llama file``
3 Start the model server:
   `/TinyLama ... llamafile -- server -- nobrowser`
4 Install langchain Community:
   pip installe langchain_ community
5 Run the agent script:
   python3 llama file-app. py

### Using Gradio UI  
1 Install Gradio:
   `
   pip insall gradio
   `
2 Run:
   `$ python3 app_gradio.py`  
3 Access the web interface at http://1 27 .0 .0.  1 :78 60/

### Multi-Agent Example  
Use a larger model like Llama 2:
```bash
wget https :// hugging face. co/Mozilla / llava -v1. s -7b -llama fil e / resolve/ main / ll ava-v1.s -7 b -q4. llama file
chmod + x llava ...
./ll ava ... llama file -- server - - nobrowser
```
Run the multi-agent application:
``` bash
python3 ll amaf ile-multiagent -app.py
``

### Ollam Example  
Install Ollma and pull the Llama model:
``` shell
ollama pul l llama2
``
Run the Ollamas App:
```shell
python olla ma-app.py
``` 

## 🖋️ Citation  
No citation information was provided in the repository.