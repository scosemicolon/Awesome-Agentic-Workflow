<!-- Original Repository Metadata
Repository: Albuta/ai-task-manager-bot
URL: https://github.com/Albuta/ai-task-manager-bot
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-07-31 17:12:21
-->

# AI_task_Manager_Bot 🤍📲 (1 ⭐) 

## 🔌 Repository Link  
https:// github.com/ AlbutaN/ ai-task-manager-bots  

## 🎯 Category  
**Primary category: Autonomous**  
- Systems that operate independently without human intervention  
- **evidence**: Keywords like "automatically", "fully automated" indicate self-operating capabilities  

## 💡 Description  
This project is an AI-powered task manager bot that automatically generates and sends personalized task summaries via WhatsApp to teams. It integrates with Google Sheets for data storage, uses OpenAI's GPT models for natural language generation, and leverages Twilio for WhatsApp messaging. The system supports automation through cron jobs or nEighty-n workflows. Visual aids such as screenshots of sample Google Sheets and WhatsApp messages are included to illustrate the input-output process.  

## 🔍 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

### 🧠 Method / Approach  
The system follows a pipeline-based architecture:  
1. **Data Ingestion**: Task data is pulled from a Google Sheet using the Google Sheets REST API with a service account.  
2. **Natural Language Generation**: A prompt is generated from the task list and sent to OpenAPI's GTP-3 or GPT4 model to produce a natural language summary.  
3. **Message Delivery**: The generated summary is then sent via WhatsApp through the Twilio API.  
4. **Automation**: The entire workflow can be triggered manually or scheduled using cron jobs, or integrated into n8N workflows for more complex automation scenarios.  

The tech stack includes Node.js for backend logic, dotenv for managing environment variables, and integration with multiple APIs for seamless communication between components.  

#### 🛠️ How to use  
1️⃣ **Clone the repository**:  
   ```bash
   git clone https:// github .com/ Albulat/ ai -task -manager -bot
   ```

2️⃝ **Install dependencies**:  
    ```bash 
    npm install
    ```

3️₊ **Set up configuration**:  
     - Create a `.env `file based on the `.env example`.  
     This should include API keys for OpenAI, Twilio, and Google Sheets.  

4️⁴ **Share access to Google Sheet**:  
      - Ensure the Google Sheet is shared with the email address associated with the Google Service Account.  

5️⒌ **Run the bot**:  
       - Manually execute the script:  
         ```bash  
         node task-bot js
         ```
       - Or set up a cron job for regular execution.  

6️❼ **Example Prompt Format**:  
        ```
        Write a friendly messag e to Anna lis ting her tasks fo r today:
        1. Fin alize UI  
        2. Syn c with team  
        Make it short an d motivating.
        ```

## ✅ Citation  
No citation information was provided in the repository.  

---  
*Note: The repository has no stars, indicating limited community engagement or visibility.*