<!-- Original Repository Metadata
Repository: bromate
URL: https://github.com/fmind/bromate
Stars: 18
Language: Python
Description: Web browser automation through agentic workflows.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 15:30:48
-->

# BromATE (0⭐)

## 🌐 Repository Link  
https:// github.com/fMind/bromATE

## ✅ Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## 📘 Description  
BromATE is anexperimentalprojectthatexploresthecapabilitiesofagentworkflowstoautomatwebbrowserinteractions. It useslarge languagemodels(LLMs),specificallyGoogle'sGemini, totranslate naturallanguagequeriesintosequencesofactionsforautomatingwebtasks. TheprojectleveragesSeleniumforbrowsercontrolandinteraction, enablingcomplexworkflowsinawebenvironment.

## 🧾 Paper Source  
No paper sourcementioned  

## 🔍 Method/ Approach  
BROMATE employs a single-agent architecture where a large language model (LLM), such as Google'sGeminy, serves as the central decision-making entity. The LLM interprets natural language queries and generates action sequences that are executed via Selenium WebDriver to automate web browser tasks. The system allows customization of the LLM through parameters like temperature, candidate count, and maximum output tokens. It also supports configuration of the browser driver (e.g., Chrome or Firefox) and execution settings, including whether to keep the browser open after completion.

## 💡 How toUse  
### Installation  
Install BromATE using pip:  
```bash  
pip install溴ATE  
```

### Setup  
Set up the Google API key for theGemini service:  
1. Obtain an APIkeyfromGoogle AIStudio: https:/ /aistudiogoogle.com/appapikey  
2. Set thesecretkeyas anenvironmentvariable:  
   ```bash  
   GOOGLE_API_KEY=YOURS_API_KEY  
   ```
   Or store it in a`.env`file:  
    ```bash
    GOOGLE_APIKEY=YOURAPIKEY
    ```

### Usage Examples  
#### Example 1：Subscribe to theMLOPsCommunityNewsletter  
```cmd
bromo "Openthehttps://MLOPT.Communitywebsite.Clickonthe'Join'link.Write theaddress'hello@mlop'"
```

#### Example2：FindthelatestversionofthePythonlanguage  
```shell
brome --interaction,stay_open=false --agent,name="gemini1.0prolatest" "GotoPython.org.Clickonthedownloadspage.Clickon thePEPlinkforfuturePythonrelease.Summarizethereleasescheduledates."
```

The tool accepts various command-line arguments to customize behavior, such as specifying the agent name, setting interaction mode, and controlling browser execution.

## ⚙️ Citation  
No citationprovided