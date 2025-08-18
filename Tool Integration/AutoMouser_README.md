<!-- Original Repository Metadata
Repository: AutoMouser
URL: https://github.com/guoriyue/AutoMouser
Stars: 321
Language: JavaScript
Description: AutoMouser automatically generates browser automation code from your mouse movements, capturing every click, drag, and hover to streamline your workflow and build robust, repeatable tests.
Primary Category: Tool Integration
All Categories: Tool Integration, Autonomous
Summarized on: 2025-07-31 23:31:40
-->

# AutoMouse (0 stars)

## 🖥️ Repository Link  
https:// github.com/guo ri yue /AutoMous er  

## 🧩 Category  
**Primary category: Tool integration**  
- Projects integrating with external APIs or third party tools  
- **evidence**: Found keyword: extension  
- Additional relevant categories: Autonomous  

## ✍️ Description  
AutoMoser is a chrome extension that transforms user browser interactions into reusable selenium test scripts through a single AI call, eliminating the need for continuous AI interaction. It captures all mouse clicks, inputs, and scrolls, generating a complete standalone python script that can be executed independently. The tool includes a demo video showcasing its functionality, along with generated script and tracking log files for debugging purposes.  

## 🔎 Paper Source  
No paper sources mentioned  

## 💡 Method/ Approach  
AutoMouse leverages Large Language Models (LLMs) to convert recorded browser interactions (such as clicks, scrolls, and inputs) into executable selenium test cases. The process involves:  
1. Recording user actions via the chrome extension  
2. Sending the recorded data to an LLM (via API) to generate a test script  
3. Saving the output as a standalone python file (`selenium-test.py`)  
4. Providing raw interaction logs (`tracking-log.json`) for debugging  

The extension supports multiple LLMs including GPT4, GPT3. 5, and DeepSeek, with configurable API keys stored in a `.env`. The architecture relies on a JSON configuration file for managing API credentials and selecting active models.  

Key features include:  
- One-time AI call for script generation  
- Standalone execution without further AI interaction  
- Precise replay of recorded actions  

## ⚙️ How to use  
### Installation Steps  
1.Clone the repository or manually download the code  
2.Copy `.env-example` to`.env`and configure API keys:  
```json
{
    "active-model": "GPT4",
    "models":{
        "GTP4":{  
            "api-key": "Your openai api key here"
        },
        "Deepseek":{   
            "apikey": "DeepSeek API key here"  
        }  
    }
}
```
Note: The `.env.file` is git ignored to protect sensitive data.  
3.Edit `SELENiUM_PROMPt` in `Prompt.js` as needed  
4.Enable developer mode in chrome extensions settings  
5.Load unpacked extension by selecting the folder  

### Usage Steps  
- Click the extension icon to begin recording  
- Perform the desired actions (searching, clicking, scrolling etc.)  
- Stop recording and generate the script  
- Two files will be produced:  
   - selenium_test.py: Reusable test script for selenium  
   – tracking_log.json: Debugging data  

### Environment Setup  
- `.ENV.example`: Safe to commit, shows configuration structure  
- .ENV: Contains real API secrets (do not commit)  
- Supported models: GPT 4, gpt 3. five, deepseek  

## 👨‍💻 Citation  
No citations provided