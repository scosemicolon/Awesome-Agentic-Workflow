<!-- Original Repository Metadata
Repository: agenticSeek
URL: https://github.com/Fosowl/agenticSeek
Stars: 20481
Language: Python
Description: Fully Local Manus AI. No APIs, No $200 monthly bills. Enjoy an autonomous agent that thinks, browses the web, and code for the sole cost of electricity. 🔔 Official updates only via twitter @Martin993886460 (Beware of fake account)
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-07-31 18:29:47
-->

# AgENTICSeek:Private, Local Mans Alternative.  (0⭐)

## 🖥️ Repository Link  
https:// github.com/Fossowl/agenticeek

## ✅ Category  
**Primary category: Autonomous**  
- Systems designed to operate independently without human intervention  
- **Key evidence**: The project emphasizes autonomy through features like self-directed web browsing, task planning, and autonomous coding assistance  

- **Other relevant categories:** Planning &Reasoning  
- Evidence: The tool supports complex task decomposition, multi-agent collaboration, and logical decision-making processes  

## 📘 Description  
Agenticseek is a fully local, privacy-focused AI assistant that enables autonomous operations such as web browsing and coding without relying on cloud infrastructure. It provides a voice interface and integrates with various AI models to perform tasks like searching, analyzing, and executing code. The project aims to serve as a local alternative for tools like Manus AI, emphasizing security and control over user data. A logo image is included in the repository, highlighting the project’s branding.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔍 Method / Approach  
AgENTICSeek leverages a modular architecture that allows for autonomous execution of tasks through integration with multiple AI models and external services. Key components include:

- A **web-browsing module** that autonomously performs searches, extracts information, and interacts with websites.
- An **autonomous coding assistant** that supports writing, debugging, and running code in several languages (Python, C++, Go, etc.) locally.
- A system for **agent selection**, where the platform identifies the most suitable AI model for a given task.
- Integration with **local reasoning models** via Ollama, LM Studio, and similar frameworks.
- Utilizes **Redis** for internal state management and **Doker** for service orchestration (e. g., SearXNG for search capabilities).

The system operates entirely offline, ensuring data remains on the user's device, and offers a voice-to-text interface for natural interaction.

## 💡 How to use  
To set up and use Agenticseek, follow these steps:

### 0. Prerequisites  
Ensure you have:
- Git installed
- Python ³.1₀.x
- Docker Engine & Compose (V2)

### ¹. Clone the Repository  
```bash
gitclone https:// github. com/Fos owl/agenticseek.git
```
Navigate to the project directory:
```bash 
cd ag enticseek
`` `
Rename the example environment file:
``` bash
mv.env.example . env
``

### ². Configure Environment Variables  
Edit the `. env` file and update the following parameters:
- `SEAR XNG_BASE_ URL`: Default value is fine unless you're running a custom instance.
- `WORK_DIR`: Set this to your preferred working directory path.
- Other API keys (e g., OPENAI_API KEY, ANTHROPIC API KEY) are optional and should be configured if you want to integrate with external APIs.

Example configuration:
```env
SE ARXNG BASE_URL=" http://1 27 .0. 0 .1: 80 8 0"
RED IS_BASE_URL = " redis://redis :63 79 /0 "
WORK_DIR = "/ Users/mlg /Documents/workspace_for_ ai"
OLL AMA_PORT = "11 43 4"
L M_STUDIO PORT = " 12 34 "
CUST OM_ADDITIONAL_LL M_PORT =  "1  14 35 "
```

## 🎯 Citation  
No citation information was provided in the documentation.