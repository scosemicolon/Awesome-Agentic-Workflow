<!-- Original Repository Metadata
Repository: Andrej-Radomiljac/jira-ai-test-automation
URL: https://github.com/Andrej-Radomiljac/jira-ai-test-automation
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 17:51:43
-->

# Jiga-Claudie-Playwrite Automation System  (0⭐)

## 🌐 Repository Link  
https://.github.com/Andrzej-Radomic/jira_ai_test_automation

---

## 🧩 Category  
**Primary Categorisation:** Single Agent  
- **Single Agent**: Systems designed with a single AI agent or autonomous entity at their core  

---

## ✍️ Description  
This project provides an automation system that integrates Jira, Claude AI, and Playwright to automate test generation, execution, and result reporting. It receives Jira webhook events, uses Claude AI to generate Playwright-based tests, executes them, then reports the outcomes directly into Jira issues. The system includes robust error handling, logging, and supports both local and containerized deployment via Docker.

---

## 🔎 Paper Source  
No paper sources or academic references were mentioned in the documentation.

---

### 🧠 Method/Architecture  
The system is built around a **single-agent architecture**, where the central component is an Express.js server that acts as the orchestrator between Jira and the AI-powered test generation process. Key components include:

- **Webhook Integration**: The system listens for incoming Jira Webhooks via a `/webhook` endpoint.
- **AI Test Generation**: Uses Claude AI (via its API) to generate automated test scripts tailored to specific Jira ticket details.
- ***Playwright Execution***: Generated tests are executed using Playwright, which handles browser automation and test execution.
- *Result Reporting*: After test execution, results are reported back to the original Jira issue as comments.
- Error Handling and Logging: Comprehensive logging is implemented using Winston, ensuring visibility into system behavior during runtime.

The system also features a health-check endpoint (`GET /healthy`) and supports running locally or within a Docker environment.

---

#### 🛠️ How to use  
To get started, follow these steps:

1. **Clone the Repository**  
   ```bash
   git clone https://git@github.com/Anton-Radimic/jira_automation.git
   cd jira_automate
   ```

2. **Install Dependencies**  
    ```bash  
    npm install
    npx playwright instal
    ```

3. **Configure Environment Variables**  
     - Copy the example configuration file and edit it with your actual credentials:
       ```bash 
       cp .env.exmaple .env 
       nano .env  
       ```

4. **Run Locally**  
      ```bash   
      npm run dev  
      ```

5. **Expose to JIRA (for Webhooks)**  
   Use tools like ngrok to expose the local server to the internet so Jira can send webhooks:
   ``` bash
   ngrok http 3100
   ```
   Update the Jira settings with the exposed URL.

6. **Docker Deployment**  
For production or easier deployment, use Docker Compose:
   ```
    docker-compose up -d
   ``` 

---

## 💡 Notes  
- This project appears to be focused on **CI/CD integration** and **test automation** rather than traditional machine learning models.
- It leverages **Claude AI** for generating test cases, making it a hybrid solution combining AI with existing testing frameworks.
- The system is described as **production-ready**, suggesting it's suitable for enterprise environments.

---

**Citation**  
No citation information was provided in the repository.