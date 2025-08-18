<!-- Original Repository Metadata
Repository: AI-Agent-Debate_Autogen_Turtorial
URL: https://github.com/stephenlzc/AI-Agent-Debate_Autogen_Turtorial
Stars: 16
Language: Python
Description: 🤖 基于AutoGen的AI辩论系统 | 🗣️ 支持中文交互 | 🔄 多智能体协作 | 📝 自动记录辩论过程  🤖 AI Debate System based on AutoGen | 🗣️ Chinese Interaction | 🔄 Multi-Agent Collaboration | 📝 Auto Debate Recording
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 16:28:10
-->

# AI辩论文代理系统(AI Agent DebateSystem) (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/ stephen lzc / AI -Agent -Debate _Autogen _Turtorial  

## 🧩 Category  
**PrimaryCategory: Multi-Agent System**  
- Systems involving multiple interacting agents or entities working together toward a common goal  
- Includes support for roles like proponent, opponent, and judge  

## ✍️ Description  
This project implements a **multi-agent debate system** using the AutoGen framework. It enables structured debates between multiple AI agents (proponents, opponents, and a judge). The system supports customizable topics, automated record-keeping, and integration with both OpenAI APIs and custom LLMs. It provides a Chinese interface and includes detailed documentation for setup and use.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the README.  

 ## 🧠 Method/ Approach  
The system is built using the **AutoGen framework**, which facilitates multi-agent conversations through role-based agents and dialogue policies. Key components include:  

- **Role-Based Agents**: Proponents, Opponents, and Judge agents with predefined behaviors and messages.  
- **Structured Dialogue Flow**: A defined sequence of turns where agents exchange arguments and respond to each other.  
    - Each round involves argument generation, rebuttal, and evaluation by the judge.  
  - **Automated Record Keeping**: Debates are logged in JSON and text formats for later review.  
 - **Customizability**: Users can define their own system messages, set maximum rounds, and choose between different LLM models via environment variables.  

The system leverages **OpenAI APIs** as default, but also allows for integration with **custom LLM endpoints**.  

### Technical Architecture  
- Main script (`main.py`) orchestrates the debate process.  
   - Initializes agents, loads configuration from `.env`, and starts the debate loop.  
     - Uses `AutoGen`'s `Dialogues` class to manage interactions between agents.  
       - Each agent has its own `role` and `message history`.  
         - The judge evaluates the final outcome and declares the winner.  

#### Key Features  
- Supports **Chinese UI** and **English version** of the documentation.  
      - Allows for easy localization and accessibility.  
        - Enables users to input custom prompts and system messages.  

        ## 🚘 How toUse  
        ### Installation Steps  
        1. Clone the repository:  
           ```bash  
           git clone https:/ /github.com /stephen l zc /AI -Agent-Deb ate_Auto gen_Turtoria l.git  
           cd AI -Ag ent-Debat e_Auto ge n_Turto rial  
           ```

        2. Install dependencies:  
            ```bash
            pip install - r requirements.txt  
            ```

            3.Configure environment variables:  
                ```bash   
                cp .env.s ample .env  
                ```
                Edit `.env` file to add your API keys and configurations.  

                ### Usage Example  
                1.Run the program:  
                    ```bash    
                    python main.py  
                    ```

                    2.Follow the prompts to:  
                        - Input the debate topic  
                        – Set the maximum number of rounds  
                        — Define system messages for proponents and opponents  
                        • Provide descriptions for both sides  

                        3.The system will automatically conduct the debate, with the judge guiding the discussion and announcing the winner at the end.  

                        ### Output  
                        Debate records are saved in the `debates/` directory in both **JSON** and human-readable **text** formats.  

                         ## 📜 Citation  
                         No citation information was provided in the repository.  

                          ## 🛡️ Security & Best Practices  
                          - Ensure that API keys are kept secure and not exposed in public repositories.  
                            - Use virtual environments to isolate dependencies.  
                              - Regularly clean up the `de bates/ `directory to prevent disk space issues.  
                                - Check network connectivity and API key validity when encountering errors.  

                                 ## 🤝 Contribution Guidelines  
                                 Contributions are welcome! Please follow these guidelines before submitting changes:  
                                 1.Code should adhere to PEP8 standards.  
                                 - Add comments where necessary for clarity.  
                                   - Update relevant documentation.   
                                     - Ensure all tests pass.  

                                      ## 📘 License  
                                      MIT License  

                                       ## 💌 Contact  
                                       For questions or suggestions, please submit an issue or contact the maintainer directly.