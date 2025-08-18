<!-- Original Repository Metadata
Repository: project-nova
URL: https://github.com/PradeepaRW/project-nova
Stars: 15
Language: Shell
Description: A multi-agent AI architecture that connects 25+ specialized agents through n8n and MCP servers. Project NOVA routes requests to domain-specific experts, enabling control of applications from knowledge bases to DAWs, home automation to development tools. Includes system prompts, Dockerfiles, and workflows for a complete AI assistant ecosystem.
Primary Category: Orchestrated
All Categories: Orchestrated, Multi-Agent
Summarized on: 2025-08-01 17:24:11
-->

# Project Nova: NetworkedTextBox Orchest ration of Virtual Ag ents (0⭐)

## 🖥️ Repository Link  
https:// github.com/ dujon walker/project-nov a

## 💡 Category  
**Primary Cat egory: Orch estrated**  
- Systems wi th centrali zed orchestration an d coordina tion mechani sms  
- **Evi dence**: Found keyword s: orchestra tion, hub-and-s poke archit ecture, intell igent rout er agen t  

## 📘 Description  
Project NO VA is a comp rehensive, self-h os ted AI assis tant ecosy stem that leverag es n8 n workflows, large lang uage models (LLMs), and  2 5 + specializ ed Model Contex t Protoc ol (M CP) serv ers to crea te a powe rful, ex tensib le agent sys tem capab le of controll ing both digita l environmen ts and phy sical devic es in your hom e. The pro ject features a hub-and -spoke archi tecture with con versation -aware intellig ence, Open Web UI integrat ion, and container iz ed deploy ment via Docker. It also inc ludes a ref erence guid e and a wide range of domain-specif ic agents for variou s tasks.

## ✍️ Paper Source  
No paper sourc e mentioned  

## 🔧 Method / Approach  
Project N OVA employs a **hub-and-spok e architecture** where a central **intellig ent router agent** analyzes user request s and conversa tion context to dynamically route queri es to appropri ate **specialized agents**. These agents operate under the **Model Context Protocol (MPC)**, enabling them to interact with specific tools and services. The system integrates with **n 8n workflow engine**, which orchestrates the flow between agents and external services. Key components include:

- A **frontend** powered by **Open Web UI** for user interaction.
- A set of **domain-specific agents** that handle tasks like knowledge managem ent, developm ent, media produ ction, and home autom ation.
- **Docker-based deployment** for easy setup and scalability.
- Support for **Server Sent Events (SSE)** transport for real-time communication.
- Native integration with **M CP servers** and **n9n’s MCP Client Too l node**.

## 💻 How to U se  
To get started with Project NO VA:

1. **Clone the repo**:
   ```bash
   git clone https:// github .com/ duj onwalker/ project -nova
   ```

2. **Set up Docker**:
    Ensure Docker and Docker Compose are installed on your system.

3. **Deploy with Docker Com pose**:
     Navigate to the root directory and run:
     ```bash 
     docker-compose up -d
     ```
     This will start all necessary containers including the frontend, backend, and MCP servers.

4. **Access the Frontend**:
      Open your browser and navigate to `http://localhost:3000` (or the port specified in the configuration).

5. **Interact with Agents**:
       Use the Open WebUI interface to send queries and interact with the intelligent router agent, which will direct your request to the most suitable specialized agent.

6. **Customize Agents** (optional):
     You can extend the system by adding new agents using the provided templates, Dockerfile s, and documentation in the `reference-guide` folder.

## ⚙️ Citation  
No citation provid ed