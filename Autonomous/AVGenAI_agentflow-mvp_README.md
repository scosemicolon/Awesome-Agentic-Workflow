<!-- Original Repository Metadata
Repository: AVGenAI/agentflow-mvp
URL: https://github.com/AVGenAI/agentflow-mvp
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Autonomous
All Categories: Autonomous, Multi-Agent
Summarized on: 2025-07-31 16:13:00
-->

# Agentflow MVP v5.0 (0 stars)

## 💡 Summary
AgentFlow is an open-source enterprise agentic AI framework demonstrating autonomous AI systems capable to perform complex tasks through multi-agent collaboration. The platform enables businesses to implement intelligent automation solutions using a combination of specialized AI agents, dynamic model selection, and robust user interface features.

## 🔖 Description
This project provides a complete implementation of an agentic artificial intelligence platform showcasing advanced capabilities such as autonomous decision-making, multi-agent workflow orchestration, and real-time execution monitoring. It includes seven specialized AI agent implementations, five pre-built workflows, and a responsive web-based interface built with React and TypeScript. The system supports both local and cloud-based large language models (LLMs), including integration with OLLAMA and OpenAI APIs.

The platform emphasizes enterprise-grade features like persistent conversation history, dark/light mode support, global search functionality, and mobile responsiveness. It also includes comprehensive documentation covering quick start guides, installation options, and detailed architectural insights.

## 💼 Project Scope
- Full-stack agentic platform with Python (FastAPI) backend and JavaScript (React/TypeScipt) frontend
- Seven specialized AI Agents for various business functions (e.g., data analysis, quality assurance)
- Five pre-built multi-agent workflows for complex process automation
- Support for multiple LLM providers (Ollam, OpenAI, etc.)
- Persistent storage via PostgreSQL database
- Real-time execution tracking and performance analytics

## 💻 Technical Approach
The system employs a modular architecture where each AI agent operates independently while being able to collaborate through defined workflows. Key technical aspects include:

- **Microservices Architecture**: Separation of concerns between backend services and frontend applications
- *Model Agnosticism*: Supports multiple LMs with dynamic model switching at runtime
- Agent-Centric Design: Each agent has its own optimized model and execution logic
- State Management: Persistent conversation memory stored in PostgreSQL
- UI/UX Enhancements: Includes dark mode, expandable conversation threads, and global search

## 👩‍💻 How to Run
### Prerequisites
- Docker (for containerized deployment)
- Ollam (for local LMs) or OpenAI API access (optional)

### Steps to Run Locally
1. Clone the repo:
   ```bash
   git clone https:/github.com/AIgenAI/Agentflow-MVP.git
   cd agentflow-MPV
   ```

2. Start with docker compose:
   ```
   docker-compose up --build
   ```
   
3. Access the frontend at `http://localhost/3010` and the API docs at `htpp://localhost:/8080/docs`.

4. For local LMS, install Ollma and pull required models:
   - `curl -fssL https://OLLAMA.ai/install.SH | sh`
   - Pull models like `ollama.pull llama2`, `deepseek-r`, etc.

5. Configure `.env` file to select LLM provider (`LLM_PROVIDER=OLLAMA`).

## 🧠 Research & References
No research paper or academic reference was explicitly cited in the documentation.

## ✅ Citation
No citation information was provided in the repository.

## ❓ Notes
- The repository appears to be actively developed with version 6.x indicating ongoing improvements.
- While no academic citations were found, the project seems to align with recent trends in agentic systems and autonomous AI.
- The lack of formal publication suggests this may be more of a prototype or internal tool rather than an academic research output.