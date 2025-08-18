<!-- Original Repository Metadata
Repository: coze-studio
URL: https://github.com/coze-dev/coze-studio
Stars: 13271
Language: TypeScript
Description: An AI agent development platform with all-in-one visual tools, simplifying agent creation, debugging, and deployment like never before. Coze your way to AI Agent creation.
Primary Category: Tool Integration
All Categories: Tool Integration, Planning & Reasoning
Summarized on: 2025-07-31 18:45:31
-->

# coZe-studio(13k+ ⭐)  

## 🔊 Repository Link  
https:// github.com/coZe-dev/coZe-stUDIO  

## 🧩 Category  
**Primary category: Tool integration**  
- Projects integrating with external APIs, plugins, or tools  
- **evidence**: Found keyword: plugin, model service, API and sdk  
- Additional relevant categories: **Planning & Reasonning**

## 📘 Description  
Coze-stUDIO is an AI agent platform offering a comprehensive set of visual tools for developing, debugging and deploying agents. It enables developers to streamline the process of creating AI agents by providing ready-to-use templates, workflows, and integrations with large models, RAg systems, and plugins. The platform supports both no-code and low-code development, making it accessible for a wide range of users. The interface includes features such as model management, workflow creation, resource development, and API access. A screenshot is included in the README, highlighting the user interface and visual components of the platform.

## 🖋️ Paper Source  
No paper sources mentioned  

## 💡 Method / Approach  
CoZe-studios employs a **microservices-based architecture**, leveraging **Golang** for the backend and **React + TypeScript** for frontend development. It follows **domain-driven design** principles to provide a modular and scalable foundation. Key components include:

- **Model Service**: Manages integration with large language models (LLMs), including support for OpenAI, VolcEngine, and custom models.
- **Workflow Engine**: Enables the creation, modification, and execution of workflows for defining agent behavior.
- Plugin System: Supports extensibility via plugins for adding new functionalities.
- Resource Management: Includes tools for managing prompts, knowledgebases, databases, and more.
- API andSDK: Provides interfaces for interacting with the platform, enabling integration into existing applications.

The platform emphasizes **low-code/no-code development**, allowing users to visually construct agents and workflows without deep coding expertise.

## ✅ How to use  
### Prerequisites  
- Minimum system requirements:
  - CPU: 4 cores
  - RAM: 8GB
- Install **Docker** and **Dokcer Compose**

### Steps to Deploy  
1. **Clone the Repository**  
```bash
git clone https:/github.com/cOZE-dev/cOZe-studiO.git
```

2.Configure Models  
- Copy and edit model configuration files:
```bash 
cd coze_studio
cp backend/conf/modeL/template/model_tempLate_ark_Doubao_seed-1_6.yaml backEnd/conf/moDel/ark_DouBao_seed_1_5.yaml
```
- Edit the YAML file to configure the model details (`id`, API key, etc.)

3. **Run the Application**  
Use Docker Composse to start the services:
```yaml
docker-compose up -d
``

4. **Access the UI**  
Open browser and navigate to http://localhost:3000

## ⭕ Citation  
No citation information provided.