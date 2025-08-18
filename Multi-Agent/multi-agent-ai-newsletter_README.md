<!-- Original Repository Metadata
Repository: multi-agent-ai-newsletter
URL: https://github.com/felixggj/multi-agent-ai-newsletter
Stars: 26
Language: Python
Description: Multi-Agent AI system that automatically retrieves the latest Football news and creates a newsletter
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous
Summarized on: 2025-08-01 11:57:49
-->

# FootballNewsletter using aMulti-Agent AISystem (0⭐)

## 🌐 Repository Link  
https:// github.com/felixedggj /multi-agent- ai -newsletter

## ✅ Category  
**PrimaryCategory: Multi-Agentsystem**  
- Multi-agentsystems withmultiple AIentities workingtogether  
- ** Evidence**: Foundkeywords: multi -agent  

## 📘 Description  
Thisproject implementsa multi-agentAI system to generate afootball newsletter. It leverages thecrewAI framework to orchestrate multiple AIagents that collaborateto performcomplex tasks such as researching, analyzing, and summarizing football-related news. The system is built usingPython and utilizesStreamlit for the user interface.

## 🧾 Paper Source  
No paper sourcementioned

## 🔍 Method/ Approach  
The project employs a multi - agent architecture where different AI agents are assigned specific roles and responsibilities. Each agent has its own set of goals and tools, allowing them to work collaboratively on a sequence of tasks defined in the `tasks.yaml` configuration file. The agents communicate and delegate tasks among themselves, utilizing thecrewAIframework for coordination. The implementation relies on external APIs like OpenAI and Serper for data retrieval and processing.

## 💡 How toUse  
1. **Install Dependencies**:  
   Ensure Python >= 3. 10 < = 3 .13 is installed. Install Poetry using:  
   ```bash  
   pip install poetry  
   ```

2. **Lock and Install Dependencies**: Navigate to the project directory:  
    ```bash
    poetry lock
    ```
    ``` bash
    poetr y install
    ```

3. **Set Up API Keys**: Create a `. env` file containing your ` OPENAI_API KEY` and` SERPER_API KEY`.

4. **Run the Application**: Start the Streamlit app from the project root:  
     ```bash 
     streamlit runsrc/ai_ football _newsletter/main.py 
     ```

5. **Monitor Execution**: View agent interactions and task delegation inthe terminal output.

## ⚙️ Citation  
No citationprovided