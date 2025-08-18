<!-- Original Repository Metadata
Repository: semi-agent
URL: https://github.com/etrobot/semi-agent
Stars: 16
Language: Python
Description: A simple AI Agent Framework using table software like Excel/Google Sheets as GUI
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 16:40:10
-->

# Semi.Agent (0 stars)

## 🌐 Repository Link  
https:// github.com/etrobot/ semi-agent  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
Semi-Agent is a simpleAIagentframework that enables users to create and manage AI workflows usingLLMs (LargeLanguageModels) and customtools. The framework allows for flexible scheduling of tasks through externaltablesoftwarelikeExcelorGoogleSheets, which acts as a graphicaluserinterface(GUI). It supportsintegrationwithvariousLLMproviderssuchasOpenAIandGooglePaLMviaAPIkeys. TheprojectincludesanexampleGoogleSheetforillustratinghowtheGUIcanbeusedtoconfigureandmanagetasks.  

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
The framework follows a modular design where users define task schedules via external spreadsheet tools. Key components include:  
- **LLM Integration**: Users specify models (e.g., `gpt-4`, `text-bison`) and API keys in a `.env` file.  
- Scheduling Logic: Tasks are orchestrated through a script-based workflow, allowing users to dynamically modify prompts, add/remove steps, or integrate new tools via Python scripts.  
The system leverages external spreadsheets as a GUI to simplify configuration and visualization of task sequences without requiring deep coding expertise.  

This approach emphasizes flexibility and ease-of-use, enabling non-developers to build complex AI workflows with minimal coding.  

### 📊 Visual Elements  
- A screenshot showing Google Sheets integrated with the framework is included, highlighting its role as a user interface.  
  

## ⚙️ How toUse  
1. **Install Dependencies**:  
   ```bash
   pip install - r requirements.txt
   ```

2. **Configure Environment Variables**:  
Create a `. env` file at the root of the project with one of these configurations:  
```ini
MODEL=" openai / gpt- 3. 5 - turbo - 11 06 "
OPENAI_ API_ KEY = " sk - ..."
```
Or for Google PaLM:  
```
 MODEL = " palm / text - bison - 00 1 "
 PALM_ API _ KEY =  " AI ..."
```

3. **Run the Application**:  
Execute the main script:  
   ```
   python main.py
   ```  

4. **Try in Google Colaboratory**:  
Use the provided Colab link to test the framework in a cloud environment:  
[![Colab Badge](https:/ / colab. research. google. com / assets / col ab - badge. svg)]( https://colabr esearch.google.com / drive / 1ef xYRV sC_b 4a 1E 2M qz 6q X3 cD y9 YN nJ NL ? us p= sharing )  

## 👨‍💻 Citation  
No citationprovided