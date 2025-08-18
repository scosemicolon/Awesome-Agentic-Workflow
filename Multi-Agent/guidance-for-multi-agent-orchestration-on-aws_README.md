<!-- Original Repository Metadata
Repository: guidance-for-multi-agent-orchestration-on-aws
URL: https://github.com/aws-solutions-library-samples/guidance-for-multi-agent-orchestration-on-aws
Stars: 19
Language: TypeScript
Description: Enables developers to build, deploy, and manage multiple specialized agents that work together to tackle complex workflows. Each agent focuses on a specific task, breaks down processes into manageable steps, assigns tasks to the appropriate agents, and ensures accurate, and reliable outcomes.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated, Human-in-the-Loop
Summarized on: 2025-08-01 14:59:12
-->

# Multi-Agent Collaboration (Client Support Assistant System) (⭐ 0)

## 🌐 Repository Link  
https:// github.com/aws -solutions -library -samples/guidence -for -multi -agent -orchest ration -on -aws

---

## 🧩 Category  
**Primary category:** Multi-Agent  
- Multi-Agent Systems with multiple autonomous AI agents collaborating to solve tasks  
- **evidence**: Found keyword: "multi-agent" throughout the document  

**All relevant categories:**  
- Orchestrating: Central supervisor agent coordinates multiple agents  
- Human-in-The-Loop: The system involves human interaction via chatbots and web interfaces  

---

## ✍️ Description  
This repository provides guidance and implementation details for building a **multi-agent orchestration system** on AWS, specifically tailored for **intelligent customer support**. It outlines a framework where multiple AI agents—such as a Supervisor Agent, Order Management, Product Recommendation, Troubleshoot, and Personalization Agents—collaborate to deliver personalized and efficient customer service. The system leverages **Amazon BedRock**, **AWS Lambda**, **DynamoDB**, and **Athena** to process user inquiries, manage sessions, and retrieve data dynamically. A diagram illustrating the architecture is included, showing the flow from user input to agent coordination and response generation.

---

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the documentation.

---

### 🛠️ Method / Approach  
The system employs a **centralized orchestration model** where a **Supervisor Agent** acts as the main coordinator, routing user queries to appropriate **sub-agents** based on intent. Each sub-agent performs specific functions like:

- **Order Management Agent**: Retrieves order and inventory data using SQL queries executed via **Action Groups**.
- **Product Recommendation Agent**: Provides personalized product suggestions.
- *Troubleshooting* and *Personalization* agents address technical issues and tailor experiences respectively.

The **runtime chatbot** is built using **React**, communicating with backend services via **WebSocket API** and **Lambda functions**. The **AmazonBedrock Converge API** is utilized for reasoning and retrieving knowledge from a document store. The entire system is hosted securely using **AWS Waf**, **CloudFront**, and managed via **Cognito** for authentication.

---

#### 🧱 Architecture Highlights:
- **User Interface**: React-based web app with WebSocket integration
- Backend Services:
  - AWS Lambda for processing logic
  - Amazon BedRock for conversational intelligence
  – Amazon Athena for SQL querying
  — Amazon DynamoDB for session storage
- Security: AWS WAF, CloudFront, and Cognito

---

### ✅ How to use  
Follow these steps to set up and run the system:

#### 1. Clone Repo & Install Dependencies
```bash
git clone https:// github .com/aws - solutions - library - samples/guid ance - for - multi - agent - orchestration - on - aws
cd guidance-for-multi -agent-orchestation-on- aws
npm install
```

#### 2. Bootstrapping AWS Account
- Set up AWS credentials using `aws configure`
- Create necessary resources (e.g., S3 buckets, Lambda functions, DynamoDB tables)

#### 3. Setup Website
- Configure AWS Amplification for frontend integration
``` bash
npx amplify init
n px amplify add auth
n p x amplify push
```
- Deploy the React app to Amazon SaaS or CloudFront

#### 4. Run Web App Locally
```shell
npm start
````

#### Deployment to CloudFront
- Follow the guide in the `Deploy WebApp` section to deploy the site using AWS CLI and CloudFormation templates.

---

⚠️ Note: Detailed configuration and infrastructure setup may vary depending on specific AWS environment and IAM permissions.

---

💡 **Key Features:**
- Dynamic SQL query generation from natural languages
- Persistent customer profiles for personalization
- Seamless multi-agent coordination
- Secure and scalable deployment on AWS

---

#### ❓ Cleanup
After testing, follow the cleanup instructions in the repository to remove deployed resources and avoid unnecessary charges.

---

✅ **Prerequisites:**
Ensure you have:
- AWS account with proper IAM roles
- Basic familiarity with AWS services (Lambda, DynamoDb, Bedrock, etc.)
- Node.js and npm installed

---

📌 **Citation**  
No citation information was provided in the README. If citing this project, consider referencing it as an AWS Solution Library Sample.