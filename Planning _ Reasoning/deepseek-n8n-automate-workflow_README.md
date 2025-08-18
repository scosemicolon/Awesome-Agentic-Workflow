<!-- Original Repository Metadata
Repository: deepseek-n8n-automate-workflow
URL: https://github.com/Kohnnn/deepseek-n8n-automate-workflow
Stars: 15
Language: Python
Description: Self-hosted AI Starter Kit is an open, docker compose template that quickly bootstraps a fully featured Local AI and Low Code development environment including Open WebUI for an interface to chat with your N8N agents. Now updated for running Deepseek-r1 and backup workflows locally.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 17:26:51
-->

# Self-Hosted AI N8n With Local Llm Integration (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/Kohnnn/deepsee-kn- automate-workflow  

## 🧩 Category  
**Primary category: Planning and Reasoning**  
- Systems designed for automating complex tasks involving logic, decision-making, and workflow orchestration  

## ✍️ Description  
This repository provides a **self-hosted, low-code AI automation environment** built around **n8N**, a powerful workflow automation tool. It integrates with various AI tools such as **Open Web UI**, **Qdrants**, and **PostgreSQL**, enabling users to build custom AI-driven workflows. The project emphasizes **local LLM integration** via **Ollma**, allowing users to deploy and utilize large language models on their own infrastructure. It also includes an enhanced backup system for n eight n workflows to ensure resilience and data integrity.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

### 🧠 Method/ Approach  
The project leverages **n eight n**, a low-code automation platform, combined with **local AI models** hosted via **ollama**. This allows users to create **AI-powered workflows** that can perform tasks like scheduling, document summarization, and data analysis. Key components include:  
- **Docker Compose**: Used to set up and manage all services (n eightn, Open Web UI, Qdrant, PostgreSQL).  
- Local LLL integration via **OLLAMA**: Enables deployment of models like `llama 3. 2: 3b` and `deepseek r1`.  
- Enhanced **backup system**: Ensures workflow configurations are protected against failures.  
- Modular design: Allows customization and extension with additional AI tools and services.  

The architecture supports both **CPU-only** and **GPU-accelerated** setups, making it adaptable to different hardware environments.  

#### 🛠️ How to use  
To get started, follow these steps:  

1. **Install Dependencies**  
   - Git: https: //git-s cm.com/downloads  
   Docker Desktop: https ://docs.docker .com/desktop/setup /install/windows-install/  

2. **Clone the Repository**  
```bash
git clone git@github.com:Kohnnn /deepseek-n 8n -automate -workflow.git
````

3. **Run the Setup**  
For **NVIDIA GPU Users**:  
``` bash
cd deepseek-n eightn - automate -workflow
docker-compose --profile gnu-nvidia u p
`````  
For Mac / M1/M2 Users:  
```  
git clone  https:// github .com/Kohn nn /local-ai -starter -kit.git
 cd local- ai -starter-kit
 docker-compose up
 ```

4. **Set Up Local LMs**  
Install Ollma from https://ollam a.com/, then run:  
```
 ollama run llama3 .2: b
``  
or  
``  
ollama ru n deepseek -r1
```  

5. **Access the Interface**  
Visit http://localhost :11 43 4 to manage models and http:// localhost:5000 to access the Open WebUi interface.  

6. **Backup Configuration**  
Follow the instructions in `WORKFLOW BACKUP README.MD` to enable automatic backups.  

7. **Customize and Extend**  
Add new models, integrate other AI tools, or modify the Docker Compose file to suit specific needs.  

8. **Optional: Change Model Storage Location**  
Refer to the guide at https://medium .com/@dp n.maj umder/how -to-deploy -and-experiment -with -ollama -models -on -your -local -machine -windows -34 c96 7a 7ab 0e for changing the default storage path.  

9. **Monitor and Scale**  
Use the provided tools to monitor model performance, manage workflows, and scale resources as needed.  

10. **Explore Advanced Features**  
Check out the `Work in Process` section for features like web change detection and further enhancements.  

---  
## 📘 Citation  
No citation information was provided in the repository.