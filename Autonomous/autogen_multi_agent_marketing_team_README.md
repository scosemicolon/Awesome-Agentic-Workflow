<!-- Original Repository Metadata
Repository: autogen_multi_agent_marketing_team
URL: https://github.com/MoRaouf/autogen_multi_agent_marketing_team
Stars: 5
Language: Python
Description: A multi-agent autonomous AI Marketing team that can work collaboratively & autonomously to accomplish multiple tasks.
Primary Category: Autonomous
All Categories: Autonomous, Multi-Agent
Summarized on: 2025-08-02 05:46:36
-->

# autogenic_multi_agent-marketing_team  (0 stars)

## 🌐 Repository Link  
https:// github.com/MorRaou/autogenn_multi_agent_marketin_team

### 🧾 Summary  

## 🎯 Category  
**Primary category: Autonomous**  
- Systems designed to operate independently without human intervention  
- **evidence**: Keywords such as "autonomous" and "collaboratively & autonomously" indicate self-operating capabilities  
- Additional relevant categories: Multi-Agent  

## ✍️ Description  
This repository contains a **multi-agent autonomous marketing team** built using Autogen framework. The system simulates a collaborative team of AI agents responsible for various marketing functions including content creation, editing, design, market research, and SEO optimization. The agents work together to execute marketing campaigns autonomously. While no visual elements like diagrams or screenshots are explicitly included, the structure of the agents and their roles suggests a well-defined architectural design for autonomous task execution.

## 💡 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔧 Method / Approach  
The project leverages the **Autogen framework**, which enables the creation of multi-agent systems where agents communicate and collaborate to solve complex problems. The approach involves defining distinct agent roles within a marketing context:

- **Content Team**: Composed of specialized agents for content creation (ideas, writing), editing, and graphic design.
- **MarketResearch Team**: Includes agents focused on gathering market insights, conducting competitor analysis, and optimizing SEO strategies.

The system utilizes external tools such as `Serp` for real-time web searches and Google Ads for SEO insights. It relies on API integrations and is configured via `.env` files and JSON configurations for OpenAI models and API keys.

## ✅ How to use  
To set up and run the application, follow these steps:

1. **Install dependencies**:
   ```bash
   pip install autogen streamlit
   ```

   > Note: The original README mentions `pyautogen`, but the correct package is likely `autogen`.

2. **Configure API Keys**:
    Create a `.env file` with the following contents:
    ```env
    OPENAI_APIKEY="your_openai_api_key"
    SERPAPI_KEY="your_serpapi_key"
     ```

    > Note that the README lists three different API keys (`SERP`, `SERPER`, and `GOOGLE ADS`) which may require clarification or consolidation.

3. **Run the Application**:
     ```bash  
     streamlit run app.py
     ```
     > The actual entry point might be named differently (e.g., `Home.py` or `app.py`). Confirm the correct script name from the repository's directory structure.

## ⭑ Citation  
No citation information was provided in the repository.