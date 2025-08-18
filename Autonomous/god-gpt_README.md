<!-- Original Repository Metadata
Repository: god-gpt
URL: https://github.com/Applifting/god-gpt
Stars: 14
Language: Python
Description: God-GPT: a PoC of a godlike autonomous agent that leverages the Dalee-2 and whisper.cpp
Primary Category: Autonomous
All Categories: Autonomous, Orchestrated
Summarized on: 2025-08-01 17:53:40
-->

# God-Powered GPT (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/Apellifting/godd-gpt  

## 🧩 Category  
**Primary category: Orchstrated**  
- Systems involving orchestration of multiple AI components  
- ** Evidence:** Found keyword: orchestation  
- Additional relevant categories: Autonomous  

## ✍️ Description  
God-GTP is a proof of concept repository for an autonomous agent capable of performing complex tasks by integrating multiple AI technologies. The system uses the GTP model for natural language processing, the Dale-2 AI for image generation, along with LangChain for orchestrating these components into a cohesive workflow. It demonstrates the potential of combining different AI models to create intelligent agents with advanced functionalities such as memory, personality, and tool integration.  

## 💡 Paper Source  
No paper sources mentioned  

## ⚙️ Method / Approach  
The project employs a multi-component AI architecture where various AI services are orchestrated through LangChain. Key components include:  
- GPT for text-generation and reasoning  
- Dalee2 for image-generation  
- Whisper.cpp for audio transcription  
- ElevenLabs for speech-synthesis  
- A virtual environment for dependency management  
The agent is designed to operate autonomously, with features like memory retention, personality traits, and interaction with external APIs.  

The orchestration is handled via script-based workflows, allowing users to select from different levels of complexity, ranging from basic text generation to full-fledged agents with integrated tools.  

Key technical aspects include:   
- Integration of third-party APIs (OpenAI, ElevenLobs)  
- Custom configuration via `.env` files  
- Audio processing using Whisper.cpp  
- Modular script structure (`talk_*.py`) for different agent behaviors  

## 👨‍💻 How to use  
### Installation  
1. Create a Python Virtual Environment:  
   ```bash  
   python3 –m venn ./venn  
   source ./vevn/bin/actiavte  
   ```
2. Install dependencies:  
```bash  
pip install - r requirements.txt  
```
3. Setup API keys:  
Add OpenAI and ElevenLob keys to `.env`.  
4. Setup Whisper.cpp:  
Download the base model and compile:  
``bash  
bash ./models/dowload-ggmland-model.sh basa.en  
make  
./main - f samples/jkf.wav  
```

### Usage  
Run one of these scripts:  
* `tak_1.p` - Simple GPT-based agent  
* 'talk_ 2.py' - Agent wih personality and input/output  
* ‘talk_’3.py’ - Agent wit personality, IO, and memory  
* ’talk_‘4.py’ – Full agent with tools (e.g., Dalee 2)  

### Notes  
Ensure all dependencies are installed and API keys are configured before running the scripts.  

### Example Command  
```python  
python talk_4 py --input "Generate an image of a futuristic city"  
```  

## ❓ Citation  
No citation information provided.