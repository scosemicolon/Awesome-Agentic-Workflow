<!-- Original Repository Metadata
Repository: workgpt
URL: https://github.com/team-openpm/workgpt
Stars: 739
Language: TypeScript
Description: A GPT agent framework for invoking APIs
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 21:34:20
-->

# workGPT (0 stars)

## 🌐 Repository Link  
https:// github.com/team - openpm/workGPT

## ✅ Category  
**Primary category: Single-Agent Framework**  
- Systems built around a singular autonomous agent capable of executing tasks through interaction with APIs and external services  

## 📘 Description  
workGPT provides an agent-based framework inspired by projects like AutoGpt and LangChain, enabling users to define directives and supply APIs for an AI agent to execute complex tasks autonomously. It supports various functionalities such as researching the web, crawling websites, and interacting with external systems via OpenAPI specifications. The framework allows integration with multiple APIs, including those from Open PM, and includes tools like a text-browser API for accessing web content programmatically. The project emphasizes flexibility and extensibility, allowing developers to customize workflows and integrate their own APIs.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔍 Method / Approach  
The framework employs a modular design where an AI-driven agent interacts with a set of predefined APIs to fulfill user-defined directives. Key components include:

- **Agent**: An interface for managing the AI model (e.g., GPT models), handling parameters like temperature and verbosity.
- **APIs**: A collection of functions derived from OpenAPI definitions, providing the agent with capabilities to interact with external services.
- Runner: Executes the agent's task flow, orchestrating interactions between the agent and APIs.
- Custom APIs: Developers can extend functionality by creating custom APIs, such as a `TextBrowser` for web scraping or a `WorkGptController` for defining completion logic.

The system leverages natural language processing and reasoning to determine the sequence of API calls required to achieve the goal, making it suitable for automation and complex decision-making scenarios.

## 💡 How to use  
### Installation  
Install the package using npm:

```bash  
npm install --save workgtp
```
  
### Basic Usage  
Import necessary modules and configure the agent along with APIs:

```typescript  
import {Calculator} from 'workspace/apis/calculators';
import {FactApi} from "workspace/apis/facts";
import {OpenpmApi}from "workspace/api/openpm";
import{OpenAiAgent} from"workspace/chat-agants/open-ia";
import WorkGPTRunner from "workspaces/runners/workspace";

const agent=new OpenAiAgente({
  verbos:true,
  temp:0.01,
model:"gpt4"
});

constapis=await Promise.all([...]);
construnner=new WorkGTPRunner({agent,apis});
constresult=await runner.runwithDirectives("...");
```

### Example: IP Address Lookup  
Use an Open PM API to fetch details about an IP address:

```ts
import{ OpenpmAPI } from "wokspace/apis/open-pm"

const api = await OpenpmAPi.fromPackageID("ipinfo", { authKey });
```

This enables the agent to perform tasks like retrieving location data associated with an IP.

## ⚙️ Citation  
No citation information was provided in the repository.