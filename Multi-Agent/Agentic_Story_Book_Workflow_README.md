<!-- Original Repository Metadata
Repository: Agentic_Story_Book_Workflow
URL: https://github.com/breakstring/Agentic_Story_Book_Workflow
Stars: 30
Language: Python
Description: An agentic workflow for story book generation
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous
Summarized on: 2025-08-01 10:46:21
-->

# AgENTIC_Story_BOOK_Workflow  (0 stars)

## 🌐 Repository Link  
https:// github.com/breachstring/ Agentic _Story _Book _Workflow  

## 🧩 Category  
**Primary category: Multi-agent**  
- Multi-agents systems with several AI entities collaborating to produce children’s picture books  
- ** Evidence:** Found keywords such as "multi-agent", "GroupChat", "User_Proxy", "Story Editor", "Review Agent", and "Sub-AgENTS"  
- Additional relevant categories: Autonomous  

## ✍️ Description  
This project provides a multi-agent framework for developing children's storybooks using AutoGen, a library for building agent-based applications. The workflow includes multiple agents working collaboratively through different phases: gathering user input, content creation, and media generation. A diagram illustrates the multi-agent structure, highlighting roles like the User Proxy, GroupChat Managers, and specialized content creators. The final phase involves generating images, videos, or PPTs via external APIs, managed by dedicated agents.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

### 🧠 Method / Approach  
The project leverages **AutoGen**, a toolkit for building multi-agent systems, to implement a collaborative workflow for creating storybooks. Key components include:  
- A **User Proxy** agent that gathers initial requirements from the user.  
- Two **GroupChat** sessions where content creation agents (e,g., Story Editors, Prompt Editors) collaborate under a **Group Chat Manager**.  
  - Each group has a **content reviewer agent** that checks outputs before approval.  
    - If rejected, the item is sent back for revision.  
      - This creates a feedback loop between creators and reviewers.  
        - The process ensures iterative refinement of the story content.  
          - Final media generation (images, videos) is handled separately in `generate.py`, using an **Image Creator Agent** with internal sub-agents for generation and review.  
            - The system supports multiple **LLMs**, though recommendations favor **ChatGPT 4o** due to its reliability.  
              - **Text-to-image** capabilities are supported via **Replicate's Flux Schnells** API for cost-effective and fast generation.  

              ## 🚁 How toUse  
              ### Installation & Setup  
              1. Create and activate a Python 2.10 virtual environment:  
                 ```bash  
                 python -m venv venv  
                 source venv/bin/activate  # On Windows: venv\Scripts\activate  
                 ```
              2 Install dependencies:  
                  ```bash
                  pip install - r requirements.txt  
                  ```
              ### Configuration  
              Create a `.env` file by copying and modifying `.env.example`:  
              ```bash 
              cp .env.examp le .env  
              nano .env
              ```
              Set values for API keys, model names, and other parameters as described in the table.  

                ### Running the Application  
                1 Start the application to create a story:  
                   ```bash   
                   python app.py  
                   ```
                2 Modify the `story_id` in `generat e.py` to match the output from `app.py`.  
                Run the generation script:  
                    ```bash    
                    python generat e.p y  
                    ```

                      ## 📜 Citation  
                      No citation information was provided in the repository.  

                        ## 🧾 Notes  
                        - The project emphasizes **cost efficiency** by recommending **Flux Schnell** over DALL·E 3 due to lower cost and faster response times.  
                        – The **Autonomous** aspect is evident in the self-contained agents that perform tasks without direct human intervention.  
                          – The system is designed for **iterative content creation**, allowing for revisions and approvals within the multi-agency framework.