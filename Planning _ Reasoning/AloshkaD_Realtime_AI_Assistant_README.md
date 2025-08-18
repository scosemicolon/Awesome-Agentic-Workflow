<!-- Original Repository Metadata
Repository: AloshkaD/Realtime_AI_Assistant
URL: https://github.com/AloshkaD/Realtime_AI_Assistant
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Multi-Agent
Summarized on: 2025-07-31 17:30:00
-->

# **Realtime AI Assistant: Multi-agent system using GraphReasoning for Q&A** (⭐ 0)

## 🌐 Repository Link  
https:// github.com/AlohkaD /Realtime_Ai_Assistant  

## 🧩 Category  
**Primary category: Planning and Reasoning:**  
- Systems focusing on planning and reasoning capabilities  
- **Key evidence**: Keywords like *reasoning*, *cognitive* indicate focus on logical processing and decision-making  

- **Other relevant categories:**  
  - **Multi-Agent**: The project uses multiple AI agents working together to perform tasks such as transcription, question identification, and response generation  

## ✍️ Description  
This project implements a **multi-agent system** capable of **real-time audio transcription**, **question detection**, and **AI-powered answer generation**. The system processes audio inputs, identifies questions, generates responses using AI models, and displays results through a **Tkinter GUI**. It is designed for use in scenarios like Zoom meetings or webinars where live interaction is required. The architecture includes modular agents and a defined workflow for handling audio streams and generating responses. An image illustrating the system's workflow is included, showing the flow from audio capture to final response display.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.  

## 🔧 Method/Architecture  
The system follows a **graph-based reasoning workflow** involving several stages:  
1. Audio capture using `sounddevices` or other audio libraries  
2. Speech-to-text transcription using `speechrecognition` or similar tools  
3. Question detection and classification by AI agent(s)  
4. Answer generation using AI agents powered by models like those from OpenAI  
5. Display of results in a **GUI built with Tkinter**  

The system employs a **modular agent architecture**, allowing for easy extension and integration of new agents or functionalities. Key components include:  
- `agents.py`: Defines AI agents responsible for different tasks  
- `_crew.py`: Coordinates the agents' activities  
- _tasks.py_: Specifies individual tasks for agents  
- Tools for transcription and speech recognition are integrated into the pipeline  

The overall structure follows a linear flow:  
`Audio Capture → Transcription → Question Detection → Answer Generation → GUI Display`

## 🛠️ How to use  
### Installation Steps  
1️⃣ Clone the repository:  
```bash  
git clone https:/github.com/AlolshaD/RealtimelAiAssistant  
cd Realtime_AIAssistant  
```  

2️⃝ Set up a Python environment (e. g., using `virtualenv`):  
``` bash  
python -m ven venv  
source venv /bin/activate  
```  
3️₪ Install dependencies:  
```
pip install - r requirements.txt  
``` 

4️⁴ Configure OpenAI credentials:  
Create a `. env` file at the root of the repo with:  
 ```
OPENAI_API KEY = <your_openai_api_key>  
```  
  
### Running the Application  
Start the app by running:  
 ```bash  
python main.py  
```   
A Tkinter GUI will launch, displaying real-time transcriptions and AI responses.  

### Example Usage  
- The application listens continuously for audio input  
- Detected questions are transcribed and processed  
- Answers are generated and shown in the GUI  

## ⚙️ Citation  
No citation information was provided in the repository.