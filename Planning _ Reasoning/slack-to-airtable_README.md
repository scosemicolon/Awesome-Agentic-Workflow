<!-- Original Repository Metadata
Repository: slack-to-airtable
URL: https://github.com/zenaton-samples/slack-to-airtable
Stars: 6
Language: JavaScript
Description: A workflow to pull all messages from a slack channel from a specific date and add them to a google sheet and then send a private message to a slack user when its complete.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-02 02:06:26
-->

# Strolling Slack messages into Airtable (0 stars)

## 🌐 Repository Link  
https:// github.com/ zenaton - samples / slack - to - airtable  

## 🧩 Category  
**Primary category: Data Integration & ETL**  
- Systems designed for data extraction, transformation, and loading between different platforms  
- **Supporting evidence**: The project involves transferring data from Slack to AirTable, which is a classic ETL process  

## ✍️ Description  
This project demonstrates a workflow for retrieving recent messages from Slack channels and storing their details (date, author, and content) into an AirTable database. It uses Zenaton as the orchestration tool to manage the automation of this data pipeline.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

### 🛠️ Method/ Approach  
The workflow follows these key steps:  
1. **Retrieve Messages**: Fetches the most recent `N` messages from the specified Slack channel.  
2. **Check Existing Data**: Retrieves the current contents of the target AirTable table.  
3. **Data Sync**: Ensures only new Slack messages (not already stored in AirTable) are added to the table.  

The implementation leverages Zenaton's GraphQL API for dispatching workflows and scheduling tasks. It integrates with external APIs for Slack and AirTable through environment variables.  

Key technologies involved include:  
- Zenaton for workflow orchestration  
- Slack API for message retrieval  
- AirTable API for data storage  
- Environment variable configuration for API keys and settings  

### ✅ How to use  
#### Prerequisites:  
Ensure you have the following accounts and credentials:  
* Zenaton account with App ID and API Key  
* Slack account with API key  
* AirTable account with a table containing the required fields:  
   - `date` (datetime)  
   – `from` (string)  
  – `message` (text)  

#### Deployment Options:  
**Option 1: Using Heroku**  
1 Click the Deploy button: [![Heroku Deploy Button](https:/ / www.herokudcdn.com/deply/button.svg)]
2 Fill in the necessary environment variables (e.g., Slack Channel, number of messages, AirTable Table, Sheet name).  
3 Deploy the application.  

**Option: Using Zenaton GraphQl API**  
Use the following command to dispatch the workflow manually:  
```bash
curl -- request POST \
-- url 'https: // gateway.zenatom.com/graphql ' \
-- header 'Content - Type: application / json ' \
 -- header 'Authorization : Bearer YOUR_API_TOKEN ' \
  -d '
{
  "query" : "mutation ($ input: DispatchWorkFlowInput! ) { dispatchWorkFlow (input: $ input ) { id }}",
  "variables" : {
    input : {
      appId : "YOUR_APP_ID ",
      environment : "ENVIRONMENT_NAME ",
      name : "slackT oAirtableWorkFlow ",
      input : "[\" SLACK_CHANNEL \", \" 30 \",\" AIRTABLE_TABLE \", \ " AIRTABLE_SHEE T\"]"
    }
}
'
```
For scheduled execution, use the following GraphQL mutation:  
```
mutation ($input:ScheduleWorkflowInput!){
  scheduleWorkflow (input:$input){id}
}
```
with the cron expression set to `"0 14 * * *" ` for daily runs at 1 PM.  

#### Configuration:  
Set up environment variables such as:  
`SLACK CHANNEL`, `NUMBER OF MESSAGES`, `AIRTABLE TABLE`, and `AIR TABLE SHEET`.  

### ⚙️ Citation  
No citation was provided in the repository.  

---  
Note: This project appears to be more aligned with **Data Integration & Automation** than **Planning & Reasonings**, so the initial categorization has been adjusted accordingly.