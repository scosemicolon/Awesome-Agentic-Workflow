<!-- Original Repository Metadata
Repository: crewai-streamlit-news-scraper-demo
URL: https://github.com/tonykipkemboi/crewai-streamlit-news-scraper-demo
Stars: 5
Language: Python
Description: A Streamlit web application that leverages CrewAI's multi-agent system to scrape, analyze, and report on breaking technology news. Features real-time progress tracking, detailed agent outputs, and structured reporting.
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-02 03:38:47
-->

# NewsScraper with crewAI and streamlit (⭐0)

## 🌐 Repository Link  
https:// github.com/ tonykipke mboi / crewai - streamlit - news - scraper - demo  

## 🧩 Category  
**Primary category:** Multi-Agent System  
- Systems that utilize multiple autonomous agents collaborating to achieve a common goal  

## ✍️ Description  
This project demonstrates a multi-agent system using **CrewAi** and **Streamlit** to build a user-facing news scraper application. It allows users to input a website URL and retrieve the latest technology-related news articles through a series of specialized AI-driven tasks. The system includes real-time task monitoring, agent progress visualization, and output reporting via a clean Streamlit UI.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

---

## 🔧 Method/ Approach  
The system is built using a **multi-agent architecture**, where three distinct AI agents collaborate sequentially to perform the following tasks:  

1. **Lead News Scraber**: Extracts raw news articles and metadata (headlines, summaries) from a given website.  
2. **News Analysis Specialist**: Filters and identifies the most relevant and impactful news items based on criteria like recency and significance.  
3. **Report Compilation Expert**: Transforms the filtered data into structured, human-readable reports.  

All agents leverage the **gpt-3.5-turbo** model (or similar LLM), and the system integrates with the **CrawAI platform** via API calls. The front-end is implemented using **StreamLit**, providing a simple and interactive interface for end-users.  

Key components include:  
- **API Integration**: Uses CrewAI's RESTful API for agent deployment and communication.  
- Real-Time Monitoring: Tracks agent progress and displays intermediate results during execution.  
-. Secure Credential Management: Stores API keys in a `.secrets.tom` file.  
---

## 🛠️ How to use  
### 📦 Installation  
1. Fork or clone the repository:  
   ```bash
   git clone https:// github. com / tonyk ipkem boi / c rewai - s treamlit - n ew s - scrapper - demo
   cd news -scraper -crew -enterprise
   ```

2\. Set up a virtual environmen:  
```bash  
python - m venv venv  
source venv/bin/activat e  # Linux/MacOS  
.\venv \Scripts\activ ate  # Windows  
```

4. Install required packages:  
```
pip install --no-cache-dir -r requir ements.txt
```  

### 🧾 Configuration  
Create a `.stre amlit/secre ts.toml ` file with your CrewAI credentials:  
 ```toml  
 base_url = "<YOUR_CREWAI_API_URL>"  
 bearer_token = "< YOUR_CREW AI_API_TOKEN >"  
 ```  

### ✅ Run the Application  
Launch the StreamLit app:  
 ```
 streamlit run st reamlit_app. py
 ```  

---

### 🕹️ Usage Steps  
1\. Input a valid technology news site URL (like "techcrunch.com").  
2\. Click "GET NEWS" to initiate the scraping workflow.  
4\. Monitor real-time agent progress, task status, and outputs.  
5\. View the compiled report once the process completes.  

--- 

## 📘 Citation  
No citation information was provided in the repository.  

--  
*Note: This project appears to be a demonstration or prototype rather than a production-ready solution.*