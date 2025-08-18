<!-- Original Repository Metadata
Repository: ASquare010/Text2Sql-Chatbot
URL: https://github.com/ASquare010/Text2Sql-Chatbot
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Multi-Agent
All Categories: Multi-Agent, Planning & Reasoning
Summarized on: 2025-07-31 16:11:09
-->

# Chat với Cơ sở dữ liệu (Text2SQL Chatbot (0⭐))

## 🔖 Repository Link  
https:// github.com/ ASquare 01 0 / Text2Sql - Chatbot  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-agents systems with several AI agents collaborating to perform specific tasks  
- ** Evidence:** Found keywords such as "multi-agent workflow", "Text-to- SQL Agent", "Real EstateAgent"  
- Additional relevant categories: Planning &Reasoning  

## ✍️ Description  
This project implements a multi-agents workflow system powered by Open AI's G PT models. It enables users to interact with databases through natural language by converting queries into SQL statements. The system includes specialized agents for handling real estate-related inquiries and features custom memory management for each agent. The application provides both a UI interface and RESTful APIs for uploading audio/text inputs and retrieving processed outputs. Two screenshots are included showing the user interface design.  

## 💡 Paper Source  
No paper sources mentioned  

## 🔧 Method/ Approach  
The system uses a multi- agent architecture where different AI agents collaborate to achieve common goals. Key components include:  
- A **Text- to- SQL agent** that translates natural language into executable SQL queries  
- An **Real- Estate agent** dedicated to processing property-related queries  
The agents communicate and share data while maintaining their own memory states. The backend is built using Python with Flask framework, integrating OpenAI GPT-4O-Mini model for generating SQL and responding to queries. Audio inputs are processed through transcription and then analyzed for property details. The project also supports API endpoints for testing via tools like Postman and cURL.  

The system relies heavily on OpenAI APIs for NLP tasks and integrates with external services for database interactions. The architecture emphasizes modularity, allowing for easy extension of additional agents or functionalities.  

### Technical Stack  
- Programming Language: Python  
- Framework: Flask (for web server)  
- LLM: OpenAI’s GPT series (specifically gpt- 4o- mini)  
Supports audio and text-based interaction, making it suitable for voice-assisted applications.  

---

## 🛠️ How to use  
### Prerequisite  
- Python version 3 .11 .5 or higher  
- OpenAI account with valid API key  

### Setup Steps  
1. **Clone the repository**:  
   ``` bash  
   git clone https:// github .com / ASquare10 /Text2 Sql - Chat bot  
   cd Text2 Sql-Chat bot  
2. **Set up a Virtual Environment (Optional)**:  
   - Linux/macOS:  
     ``` bash
     python - m venv venv
     source venv / bin / activate
     ```
   Or Windows:  
    ``` cmd
    python -  m v env .ven v
    .venvwScripts\ activate
    ```
3. **Install Dependencies**:  
    ```
    pip install -- no-cache-dir - r requirements.txt  
    ```

   This installs all necessary libraries including Flask, OpenAI SDK, and others.  

4. **Configure Environment Variables**:  
Create a `.env `file from the sample:  
``` bash
cp .env .sample .env  
```
Edit the `. env `file with your credentials:  
```.env
OPENAI_API KEY = " your_api_key "
MODEL NAME = " gpt -4 o -mini "
TTS = “ tts -1 ”
SPEAKER NAME = “ shimmer ”
```

### Running the Application  
Start the application with:  
 ``` bash 
python main.py  
```

The application will run on ` http:// 12 7. 0.  0 .1 :50 00 ` by default.  

#### API Endpoints  
- `/ upload_audio`: Accepts audio files for transcription and property lookup  
- ` / upload_text`: Processes natural language text into SQL queries and returns results  
- `'/'`: Displays the default homepage  

##### Example Usage with cUrl  
**Upload Audio**:  
```bash  
curl - X POST http :// 1 27 .0 .0. l :5 0  1 / upload_audio \
 - H " Content-Type:multipart/form-data " \
 - F " audio_data @ path_to_audio_ file.wav "  
``

**Upload Text**:  
 ```bash  
 curl - X.POST http : // 192.168.1.1 : 501 /upload_text \
 -H " Content - Type:application/json " \
-d ' { "text ": " Find properties listed i n New York " } '  
``  

---

### 📜 Citation  
No citation information provided.  

--- 

This project offers a practical implementation of multi-agent systems for database querying, combining natural language processing with real estate domain knowledge. It serves as a good example of how to build modular, extensible AI applications using modern frameworks and cloud-based APIs.