<!-- Original Repository Metadata
Repository: CrewAI-Instagram
URL: https://github.com/Kakachia777/CrewAI-Instagram
Stars: 7
Language: Python
Description: This project is an example using the CrewAI framework 🤖 to automate the process of coming up with an Instagram post 📸. CrewAI orchestrates autonomous AI agents 🤝, enabling them to collaborate and execute complex tasks efficiently 💪.
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-02 01:36:12
-->

# AI Assistant for Instagram Marketing (0 stars)

## 📘 Repository Link  
https:// github.com/K akachia 77 7 /C rewA I-In stagram  

## 🧩 Category  
**Primary Cate gory: Autonomous**  
- Systems that operate independently without human intervention  
- **Evi dence**: Found keyword: "autonomous"  

## ✍️ Description  
This project uses the CrewA I framework to autom ate the creation o f Instagra m content. It demon strates how autono mous AI agen ts can collab orate to perform co mp lex tasks such as generating marketing content. The repo includes an image titled "Instagra m.png", likely representing the platform being targeted.

## 🖋️ Paper Source  
No paper sour ce men tioned  

## 🔧 Method/ Approach  
The pro ject leverages the Crew A I framewor k to coordinate multiple AI agents working in roles to produce content for Instagram. Key components include:

- **Agents**: Defined in `agents.py`, these represent different roles within the system.
- Tasks: Defined in `/tasks.py`, specifying what each agent needs to accomplish.
- Tools: Located in `/tools/`, providing functionalities for the agents to interact with external services.
- Model Integration: Supports local models via O llama, enabling flexible deployment options.

The system utilizes Llama 3 .1 as default, though other models can be configured through the `. env` file. The workflow involves prompting the user for an idea, then processing it through the Crew AI framework to generate a complete landing page.

## 💡 How to U se  
1. **Setup Environ ment**:
   - Clone the repo: `git clone https:// github.co m/K akachi a77 /Cre wAI -Insta gram`
   - Duplicate `. env.example` into `. env`, and configure variables for Browseless and Serper.

2. **Install Dependencies**:
```bash
poetry instal l --no-ro ot
```

3. **Configure Ollam a**:
- Install Oll ama from [ollama.a i](https ://ollama .ai/)
- Set up your local mo del using a `Modelf ile`.

4. **Run Script**:
1. Start Oll am a server.
2. Execute the script:
``` bash
python main .py
```
3. Provide your idea, and the system will generate content using the Crew Ai framework.

## ⚙️ Citation  
No citation provid ed