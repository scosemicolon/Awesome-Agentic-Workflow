<!-- Original Repository Metadata
Repository: Rail-Madad
URL: https://github.com/VidyutChakrabarti/Rail-Madad
Stars: 5
Language: Python
Description: AI based agentic workflow for automating complaint management system in Railways. (SIH1711)
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-02 04:22:24
-->

# SIK 161117 (0⭐)

## 🌐 Repository Link  
https:// github.com/VidhyutChakrahartri/RailMadad  

## 🧭 Category  
**Primary category: Autonomous**  
- Systems designed for self-operation without human intervention  
- **Key evidence**: The project is described as an "AI-driven **autonomous** workflow for **automating railway complaints**", which directly supports the classification under the 'Autonomous' category.  

## ✍️ Description  
This project is an **AI-driven automated system** aimed at managing railway complaints efficiently. It leverages **Gemini API** for natural language processing tasks and integrates with external APIs like RAPIDAPI for data retrieval. The system includes a **Streamlit-based user interface**, allowing users to interact with the application through a web browser. Visual components such as **diagrams**, **images**, and a **video** are included to illustrate the system's architecture and functionality. The project appears to focus on **chatbots** and **data mining agents** that assist in handling customer queries related to Indian Railways.  

The repository contains assets such as:
- A **gif** showing the UI interaction (`railmadad gif`)
- An **agent workflow diagram** (`agentsflow png`)
- **Images** representing different agent types (`chatagent`, `dataagent`)

## 💡 Paper Source  
No paper sources, academic citations, or research links were mentioned in the README or repository metadata.  

### 🧠 Method / Approach  
The system employs an **end-to-end AI-driven workflow** for **complaint automation** within the railway domain. Key components include:
- **Natural Language Processing (NLP)** using Google’s **GemINI API** to understand and respond to user queries.
- Integration with **external APIs** (e.g., RAPIDs API) to fetch real-time data about train schedules, cancellations, etc.
- A modular design featuring multiple **agents**:
  - **Chatbot Agent**: Handles user interactions via text input/output.
  - Data Mining Agent: Extracts relevant information from databases or other sources.
- **StreamLit** is used to build a simple yet functional **web interface** for end-user access.
- The system is built with Python and relies on libraries listed in `requirements.txt`.

## 🛠️ How to use  
To set up and run the project locally, follow these steps:

1. **Install dependencies**:
   ```bash
   pip install - r requirements.txt  
   ```

2. **Set up environment variables**:
   
   Create a `.env` file in the root directory with the following line:
   ```
   RAPIDS_API_KEY = "your_apikey"
   ```:  
   Replace `"your_api key"` with your actual RAPIDD API key obtained from [RapidAPI](https:/rapidapi. com/rahil khan244/api/in dia rail way irctc).

3. **Run the Streamlit application**:
    ```bash  
    streamlit run main.py  
    ```

4. **Access the UI**:
     Open your browser and navigate to `http://localhost:8501` to view the interactive dashboard.

## 📘 Citation  
No citation information was provided in the repository. If you wish to reference this project, consider citing it as a GitHub repository with the link:  
https: //github.com/vidyutchakrabart i/Rail Madad  

---  
**Note:** The project title appears to have been misformatted ("SIH 217") and may need correction.