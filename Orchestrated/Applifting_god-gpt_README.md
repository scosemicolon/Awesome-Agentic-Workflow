<!-- Original Repository Metadata
Repository: Applifting/god-gpt
URL: https://github.com/Applifting/god-gpt
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Orchestrated
All Categories: Orchestrated, Autonomous
Summarized on: 2025-07-31 18:11:21
-->

# God-Powered AI Agent (0 stars)

## 🌐 Repository Link  
https:// github.com/Apellifting/godd-gpt  

## 🧩 Category  
**Primary category: Orchstrated**  
- Systems involving orchestration of multiple AI components  
- ** Evidence**: Found keyword: orchestation  
- Additional relevant categories: Autonomous  

## ✍️ Description  
God-GTP is a proof of concept repository showcasing an autonomous agent capable of generating images via the Daleel-2 AI API, producing text through GPT models, and managing interactions using Langchain. The project demonstrates how these technologies can be integrated into a single AI framework, enabling complex tasks such as text generation with personality traits, memory retention, and tool integration.  

## 🔎 Paper Source  
No paper sources mentioned  

## 💡 Method / Approach  
The project employs a multi-component AI architecture where different AI services are orchestrated together:  
- GPT for text-generation  
- Dalee2 for image generation  
- Langchain to manage agent behavior, including personality, input/output handling, and memory  
- Whisper.cpp for audio transcription  
- External APIs for speech syntheses (ElevenLabs)  

The agent's functionality increases progressively across four scripts (`talk_*.py`) by adding features like personality, memory, and external tools.  

Key technical aspects include:  
1. Integration of multiple APIs and libraries  
2. Use of Langchain as an orchestration layer  
3. Modular script design allowing incremental feature addition  
4. Audio processing via whisper.cpp  

## ⚙️ How to use  
### Installation Steps  
1️⃣ Create and activate a Python Virtual Environment:  
```bash
python3 - m venv . /venv  
source . / venv / bin / activate  
```

2️⃝ Install dependencies:  
```
pip install - r requirements.txt  
``

3️₹ Setup API keys:  
Add OpenAI and ElevenLabs keys to `.env` file, referencing the example provided in the repo.  

4️⹂ Setup whisper.cpp:  
Download the base en model:  
`bash ./models / download-gg ml-model.sh bas e.en`  

Build and test:  
Makefile  
`./main - f samples / jfk.wav`  

### Usage Examples  
Run one of these scripts using `python`:  
- `talk _1.py`: Basic GTP agent  
- 'talk_ 2.py': Agent with Personality and I / O  
- talk_3 py: Agent with Memory  
- Talk_4 py: Full featured agent with Dalee 2 integration  

## 👨‍💻 Citation  
No citation information provided.