<!-- Original Repository Metadata
Repository: ASquare010/Chat-With-Data
URL: https://github.com/ASquare010/Chat-With-Data
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Autonomous
All Categories: Autonomous, Human-in-the-Loop, Planning & Reasoning
Summarized on: 2025-07-31 16:09:40
-->

# 💭 Chat with data (0⭐)

## ✍️ Repository Link  
https:// github.com/ ASquare10 / Chat-With-Date

## 🔶 Category  
**Primary category: Autonomous**  
- Systems designed to operate independently without human intervention  
- **Other relevant categories:** Human-in-The-Loop (due to integration of user input), Planning &Reasoning (as the system generates insights and plans responses)

## 💡 Description  
Chat-With-data is an intelligent data analytics platform that enables users to interact with their datasets via natural language conversations. The system supports generating SQL queries, creating visualizations, and deriving insights from data using conversational interfaces. It includes features like Natural Language to_SQL conversion, automated insight generation, interactive visualizations through Matplotlib, and a chat-based interface built with Streamlit. The architecture integrates multiple agents such as Text2SQl, Insight Generator, Graph Visualization, and Chat Orchestraor, which work together to provide a seamless analytical experience.

## 🔍 Paper Source  
No paper sources or academic references were mentioned in the README.

## 💼 Method/ Approach  
The project employs a multi-agent architecture where different modules handle specific tasks:

- **Text2SQLAgent**: Converts natural-language queries into executable SQL statements with automatic error recovery and multi-query generation.
- **InsightGenerator**: Uses statistical and predictive modeling techniques to uncover hidden patterns and relationships within the dataset.
- *GraphVisualization*: Leverages Matplotlib for creating visual representations of data based on natural language inputs.
- ChatOrchestrator: Manages the overall conversation flow, integrates external resources like web searches, and coordinates interactions between other agents.

The system uses SQLite as its backend for storing data and relies on GPT4 for providing AI-powered insights and recommendation. The application is built using Streamlit, making it easy to deploy and use via a web interface.

## 👨‍💻 How to use  
To set up and use the application, follow these instructions:

### Installation Steps
1. Clone the repository:
```bash  
git clone git@github.com:ASquare110/chat-with-date.git  
cd chat_with_data  
```
2. Install dependencies:
``` bash  
pip install --no-cache-dir -r requirments.txt  
```

3. Set up environment variable:
``` shell  
cp example env .env  
# Add OpenAI api key to the .env file  
``

### Running the Application
1 Start the application:
```shell  
streamlit.run app.py  
``  

2. Upload CSV files through the UI
3 Generate initial insights automatically
4. Interact with the system by asking natural language questions such as:
   - “Show me the sales trends across regions”
   - What’s the relationship between price & demand?
   - Create a bar graph showing monthly revenue

## ✅ Citation  
No citation information was provided in the documentation.