<!-- Original Repository Metadata
Repository: weaviate-agentic-workflow
URL: https://github.com/inngest/weaviate-agentic-workflow
Stars: 7
Language: TypeScript
Description: A Dinner generator agentic workflow built with Inngest and Weaviate
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-02 01:01:10
-->

# AI Dining Assistant with InNGest and Webaviate Workflow (0 stars)

## 💡 Repository Link  
https:// github.com/in ngest/we avi ate -ag entic -workflow  

## 🧩 Category  
**Primary Cat egory: Autonomous**  
- Systems that operate independently without human intervention  
- **Ev idence**: Found keyword: "automatic" in feature description  

## ✅ Description  
This project showcases an AI-driven dinner menu generation system built using Inng est and Weav iate. It leverages Retrieval-Augment ed Generat ion (RAG) to provide personalized meal plans based on user preferences such as cuisine type, dietary restrictions, and allergy considerations. The system includes features like wine pairing suggestions, shopping lists, and ingredient substitution capabilities. The project also provides visual guides through screenshots of the In ngest DevServ er UI, which demonstrate workflow execution and monitoring.

## 📘 Paper Source  
No paper sour ce mentioned  

## 🔧 Method / Approach  
The system employs a combination of **Inng est** for orchestrating asynchronous workflows and **Weavi ate** for storing and retrieving recipe and product data. Key components include:

- **Event-driven architecture**: Defined in `events.ts`, these events trigger specific functions within the workflow.
- **Workflow orchestration**: Implemented using `Inng es t.createFunction()`, allowing for multi-step processes with retry logic.
- RAG pipeline: Uses OpenAI's LLM to generate responses based on retrieved data from Weaviate.
- Data loading: Recipes and wine pair ing data are loaded into Weavite via a script (`npm run lo ad`).
- User interaction: The system accepts input parameters such as number of participants, dietary preferences, and cuisine type to generate tailored outputs.

## ✨ How to U se  
### Installation & Setup  
1. Install dependencies:  
   ```bash
   npm install
   ```
2. Clone repository and set up environment variables:  
    ```bash  
    OPENAI_API KEY=your_op enai_key  
    WCD_URL=y our_weavi ate_clo ud_url  
    WC D_API_KEY=y our_w eaviate_ap i_key  
   ```

### Running the App  
1 Start the express server:  
```bash  
npm run st art  
```

### Run Innges t server:   
```bash   
npm run inn gest  
```
3. Trigger a workflow by sending an event to the DevServer:  
Example event payload:  
````json
{  
  "da ta": {  
    "parti cipantsCount":4,  
    ...
  }  
}  
`````  
Use the Inn gest DevServer interface at http: //12 7. 0.  0 .1 :82 88 to monitor workflow execution.

## ⚙️ Citation  
No cit ation provided