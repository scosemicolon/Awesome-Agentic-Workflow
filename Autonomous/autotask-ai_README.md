<!-- Original Repository Metadata
Repository: autotask-ai
URL: https://github.com/Loyft/autotask-ai
Stars: 6
Language: Python
Description: ✨ AI Agent that uses tools and functions to autonomously complete multiple tasks.
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-02 02:41:58
-->

# AIChatbot Agent  (0⭐)

## 🌐 Repository Link  
https://.github.com/Loyalft/automate-ai  

## 🧩 Category  
**Primary category: Single-Agent System**  
- A standalone AI agent that interacts with users through a CLI interface  
- Utilizes OpenAI’s GPT models for natural language processing and task execution  
- Integrates with external APIs and supports file operations  

## ✍️ Description  
The `autotasks-ai` repository hosts a single-agent AI chatbot capable of interacting with users via the terminal. It leverages OpenAI GPT-based models to process user input, execute tasks like file manipulation, and provide dynamic responses. The bot includes features such as ANSI color coding for improved CLI readability, support for multiple GPT versions, and tracking of token costs. An accompanying flowchart illustrates the internal logic and interaction flow of the agent.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

### 🧠 Method / Approach  
The chatbot is built using a modular design centered around a main agent that communicates with the GPT API. Key components include:  
- **GPT Integration**: Uses OpenAI APIs to generate text responses and perform reasoning.  
- CLI Interaction: Accepts user input and displays output in a formatted manner using ANSI escape sequences.  
  - User prompts are displayed in green, GTP responses in blue, and system messages in yellow.  
    - This improves readability and helps distinguish different types of communication.  
      - File operations are handled via standard Python libraries (`os`, `shutil`).  
        - Functions allow reading/writing files, creating/deleting directories, and listing directory contents.  
          - These operations are executed within the context of the conversation.  
            - The agent can switch between different GPT variants (e.g., `gpt`, `gtp3`, `gt4`, `gte4-mini`) via specific commands.  
              - Token usage statistics are tracked and displayed to inform the user about cost implications.  

              ## 🛠️ How to use  
              ### Installation & Setup  
              1. Clone the repository:  
                 ```bash  
                 git clone git@github.com:Loyft/auto-task-ai  
                 cd auto-task-ia  
                 ```
               2. Install dependencies:  
                  ```bash
                  pip install --requirement requirements.txt  
                  ```
                3. Set up environment variables:  
                   Create a file named `.env`:  
                   ```bash 
                   API_KEY=<your-openai-api-key>  
                   ```
                 4. Run the chatbot:  
                    ```bash   
                    python agent.pyc  
                    ```
                  ### Usage Instructions  
                  - Start the chat by typing a message.  
                  Use the following commands to control behavior:  
                      - `/gtp` – Display the current model being used.  
                        - `/gt3` – Switch to `gpte-35-turb`.  
                          - `/gte4` – Use `gpet-40`.  
                            - `/get4-mini – Use the default `gpe-4mini` model.  
                              - `exit – Terminate the session.  
                                - View token usage and cost details with the `usage` command.  
                                  - The chat supports basic file operations:  
                                    - `read <file>` – Read content from a file.  
                                      - `write <file> <content>` – Write content to a file (overwrites existing).  
                                        - `create <directory>` – Create a new directory.  
                                          - `list <directory> – List files in the specified directory.  

                                            ## 📜 Citation  
                                            No citation information was provided in the repository.  

                                          Important notes:  
                                          The repository appears to be a personal or experimental project rather than an academic publication. It focuses on building a functional CLI chatbot with integration capabilities and customization options.