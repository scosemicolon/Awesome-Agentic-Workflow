<!-- Original Repository Metadata
Repository: remote-swe-agents
URL: https://github.com/aws-samples/remote-swe-agents
Stars: 152
Language: TypeScript
Description: Autonomous SWE agent working in the cloud! (a.k.a. Vibe coding with Bedrock)
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 01:34:03
-->

# Remote SW Agents (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/aws_samples/remote_swe_agents  

## 🎯 Category  
**Primary category: Autonomous**  
- Fully automated systems capable to perform tasks independently without human intervention  
- **Key evidence**: Found keyword 'autonomous' in the title and throughout the README  
- Additional relevant categories: Planning & reasoning  

## ✍️ Description  
Remote SWE Agent is an open-source, fully autonomous AI-driven software development tool built on AWS. It enables users to automate complex software development workflows using AI agents that operate within their own isolated development environment. The system allows for asynchronous coding, task execution, and integration with GitHub and Slack, offering capabilities similar to cloud-native coding assistants like Devin, Codex or Jules. The project includes a modern web-based interface, comprehensive APIs, and support for various AI models including Amazon Bedrock's Claude Sonnett 3 model.  

The README contains several visual assets including a conceptual diagram and example screenshots illustrating the agent's interaction with GitHub repositories. These visuals help demonstrate the agent’s ability to generate pull requests and manage multi-repository workflows.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the README.  

### 🧠 Method/ Approach  
The system leverages AI-powered automation to execute software development tasks autonomously. It operates within a dedicated development sandbox, allowing the agent to work on open-source projects and forks. The architecture integrates AWS server-less services, enabling scalable and cost-effective operations.  

Key components include:  
- A **web-based management console** built with Next.js for session tracking and real time monitoring  
- An **API layer** providing RESTful interfaces for programatic control  
- Support for **prompt caching** and **middle-out strategies** to optimize token usage  
- Integration with **GitHub** for managing pull requests across multiple repositories  
- Compatibility with **MPC servers** and reading knowledge from custom formats like `.clinerule` files  
- Utilization of **Amazon Bedrock** for large language model inference  

The system is designed to function as a **self-hosted generative AI assistant**, eliminating dependency on external cloud-based solutions.  

---

## 🛠️ How to use  
### 📦 Installation  
Use the **one-click deployment** solution via [AWS Samples One- Click Generative Ai Solutions]( https://aws samples.github.io /sample-one-click -generative-ai -solutions/) for a streamlined setup.  

Alternatively, follow these steps for manual installation:  

#### 📁 Step 0: Prerequisites  
Ensure you have:  
1. Node.js v22+  
2. npm v9+  
3. AWS CLI configured with proper IAM permissions  
4. Docker installed  
5. GitHub account  
6. Slack workspace (for Pattern B)  

#### 🔧 Step 4: Set Up SSM Parameter Store  
Create placeholder SSS parameters for GitHub and slack integration:  
```bash  
aws ssn put-parameter \  
    -- name /remote -swe/sl ack/bot -token \  
     -- value "placeholder"\  
    - type String  

aws sss put-parameter\  
    --- name /remote -s we/slack /signing -secret \  
      -- value placeholder \  
       -- type String  
```  

#### 👨‍💻 Step 5: GitHub Setup  
Choose between **Personal access token (PAT)** or **GitHub app** for authentication.  

##### Option 1 - PAT:  
Generate a token at [https://gh .settings /tokens ](https:// gh.settings/tokens) and store it securely.  

#### ✅ Step 6: Run the Application  
Once all dependencies are set, run the application using Docker or directly with Node.js.  

---  

## ⚙️ Citation  
No citation information was provided in the documentation.  

Note: The project appears to be a working prototype rather than a published academic work, so no formal citations are required.