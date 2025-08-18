<!-- Original Repository Metadata
Repository: TubeWhale
URL: https://github.com/yaninsanity/TubeWhale
Stars: 13
Language: Python
Description: TubeWhale is an open-source AI framework that automates YouTube video search, transcript retrieval, and content summarization. Users input a keyword, and TubeWhale's multi-agent system expands the search, processes video data, and provides structured summaries. Ideal for researchers and analysts, it simplifies video content exploration.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous
Summarized on: 2025-08-01 18:36:47
-->

# TubeWale 🦈✨ (1 ⭐) 

## 🔖 Repository Link  
https:// github.com/ yanins sanity/TubeWhale  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-Agent systems with several AI entities collaborating to perform tasks  
- **Other relevant categories:** Autonomous Systems  

## ✍️ Description  
TubeWhales is an AI-powered, open source multi-agent system designed for efficient searching and analyzing YouTube videos. The system uses keyword brainstormers, metadata collection from YouTube, and multilingual analysis including audio transcription and summarizations using GPT-4. It supports customizable configurations and stores results in SQLite databases. The project includes flow charts and configuration examples, making it suitable for research applications requiring automated topic generation, video analysis, and summarizing large volumes of video data.  

## 🔍 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

 ## 🧠 Method / Approach  
TubeWale leverages a multi-agent architecture where different AI agents collaborate to achieve the goal of video analysis. The process involves:  
1. **Keyword Brainstormer Agent**: Expands a base keyword to generate multiple variations.  
2. **YouTube Search Agent**: Fetches the top-k videos per variation, filters by metrics such as views, likes, or comments, and ensures deduplication.  
3. **Transcription & Summary Agents**: Utilizes YouTube captions, with a fallback to Whisper for audio transcription, followed by GPT-based summarization.  
4. **Persistence Agent**: Stores all collected data (metadata, transcripts) in an SQLite database.  
5. **Reporting Agent**: Produces a JSON output containing detailed analytics, including token usage.  

The system is highly modular and configurable, allowing users to define parameters such as the number and type of keywords, the quantity of videos to fetch, and whether to enable full audio analysis.  

### Architecture Highlights:  
- Modular agent-based design  
- Integration with YouTube API and OpenAI APIs  
- Support for both text and audio-based analysis  
- Persistent storage using SQLite  
- Environment variable-driven configuration  

## 💡 How to use  
To run TubeWhales, follow these steps:  

### Prerequisites  
Ensure you have Python installed along with required libraries such as `youtube-api`, `whisper`, and `openai`.  

### Setup  
1\. Create a `. env` file at the root of the project with your API keys and configuration settings:  
```bash  
# Example .env configuration  
YOUTUBE_API_KEYS= "AIza SyXXX,A Iza SyYYY,A I za SyZZZ"  
OPENAI API KEY= "sk-..."  
FULL AUDIO ANALYSIS= true  
PERSIST AGENT SUMMARIES= true   
KEYWORD= "Arizona homeless durin g covid1 9"  
MAX N= 2  
TOP K= 3  
FILTER TYPE= "view count"  
DB PATH= "AZcovi dhomeless db"  
CONCURREN CY= 4  
```  

2\. Install dependencies:  
Make sure all necessary packages are installed. You may need to install additional libraries depending on your setup.  

3\. Run the application:  
Execute the main script with:  
 ```bash  
 python3 main py  
 ```  

This command initiates the entire workflow, starting with keyword expansion, followed-by YouTube video retrieval, transcription, summarization, and storing results in the SQLite database.

## 📘 Citation  
No citation information was provided in the repository.