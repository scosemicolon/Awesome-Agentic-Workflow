<!-- Original Repository Metadata
Repository: agentic-workshop
URL: https://github.com/build-on-aws/agentic-workshop
Stars: 66
Language: Python
Description: Learn how to build Agentic Workflows on AWS
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 05:31:18
-->

# BuildingAgenticWorkflows onAWS (0⭐)

## 🌐 Repository Link  
https:// github.com/build -on -aws/ag entic -workshop  

## 🧩 Category  
**PrimaryCategory:Autonomous**  
- Systems that operate independently without human intervention  
- ** Evidence**: Foundkeywords:agentic,autonomous,workflow,LLM,tools,reflection  

## ✍️ Description  
This repository provides a hands-on workshop for building agentic workfl ows on AWS using AmazonBedrock. The workshop covers creating chatbots and non -chatbot workflows that leverage large language model (LLM) capabilities to perform tasks autonomously. It includes modules on integrating features like code interpreter and guardrails. A diagram titled "Gen AIStack" is included to illustrate the technology stack.  

## 🔎 Paper Source  
No paper sourcementioned  

## 💡 Method / Approach  
The workshop focuses on utilizing AmazonBedrockservices to develop agentic systems that can make decisions, execute tasks, and interact with external tools. Key components include:  
- Creating chatbots that can reason, plan, and use tools  
- Developing workflows that do not require a chat UI  
- Integrating third-party frameworks like LangChain and crewAIFor advanced agentic applications  

The approach emphasizes autonomy through LLMs, enabling systems to operate independently while maintaining safety via guardrails and knowledge bases.  

 ## 🛠️ How toUse  
1. Clone the repository:  
   ```bash
   git clone https:// github .com /build -on-aws /agentic -work shop
   ```
2. Follow the workshop modules step by step:  
    - Module 1: Build an AgentChatbot  
    ```python
    # Example code snippet from the workshop
    from langchain.agents import initialize_agent
    agent = initialize_agent(tools, llm, agent=AgentType.ZERO_SHOT_REACT_DESCRIPTION)
    response = agent.run("Write a Python script to calculate Fibonacci numbers")
    print(response)
    ```
3. Explore the integration with AmazonQDeveloper for coding and debugg ing support.  
4. Review the security and licensing details in CONTRIBUTING.md and LICENSE.  

For detailed instructions, refer to the workshop's module documentation.  

### 📜 Citation  
No citationprovided