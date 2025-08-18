<!-- Original Repository Metadata
Repository: AI-File-Organizer-Agent
URL: https://github.com/TheSethRose/AI-File-Organizer-Agent
Stars: 16
Language: Python
Description: Uses an AI agent (powered by Google Gemini via the Agno framework) to intelligently propose and execute a plan for organizing files within a specified directory on your computer.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning, Autonomous
Summarized on: 2025-08-01 16:22:34
-->

# AI-File-Organizer-Agent (0 stars)

## 🌐 Repository Link  
https:// github.com/The-SethRose /AI-File -Organizer -Agent  

## 🧩 Category  
**Primary category: Planning and Reasoning**  
- Systems that focus on planning and reasoning capabilities  
- **Reasoning**: The system leverages an AI model to generate plans for organizing data  
- Keywords: planning  

- **Other relevant categories: Autonomous**  
  - The system operates independently once initiated, making decisions and executing tasks without constant human intervention  

## ✍️ Description  
The AI File Organiser Agent is a Python-based tool that utilizes an AI-powered agent (based on Google Gemini through the Agro framework) for intelligent file organisation. It allows users to define a target directory and then proposes an organized plan based on the contents of that directory. The system supports user interaction, enabling approval, rejection, or revision of the proposed organisation plan. It also includes features like rate limit handling, debug mode, and configurable settings for security and usability.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

## 🔧 Method/Architecture  
The system employs a combination of AI-driven planning and secure filesystem interactions. Here’s how it works:

### Architecture Overview:
- **AI Agent Integration**: Utilizes Google Gemini (via Agno) to generate organisational plans.
- **Model Context Protocol**: Implements the `server-filesystem`, which provides a sandboxed environment for interacting with the local filesystem safely.
- Modular Design: Separates concerns into distinct components such as API key management, configuration parsing, and filesystem operations.

### Core Workflow:
1. **Initialization**: Loads configuration from `.env`, sets up the target folder, and connects to the AI model.
2.
3.
4.
5.

## 💡 How to use  
### Installation Steps:
1.
2.

### Usage Example:
```bash
python file_organisation_agent.py  
```

Follow the prompts to select the target location and interact with the AI-generated plan.

### Configuration Options:
- `GOOGlE_API_KEY` – Required for accessing the Gemini AI model
- `DEFAULT_TARGE_DIR` – Optional; defaults to user's Home directory
- TOP_LEVEL_ALLOWED PATH – Restricts the maximum depth of file operations
- DEBUG – Enables detailed logging for troubleshooting

## ✅ Citation  
No citation information was provided in the repository.