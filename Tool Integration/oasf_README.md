<!-- Original Repository Metadata
Repository: oasf
URL: https://github.com/agntcy/oasf
Stars: 203
Language: Elixir
Description: Open Agentic Schema Framework
Primary Category: Tool Integration
All Categories: Tool Integration
Summarized on: 2025-08-01 00:45:10
-->

# OpenAgentic SchemaFramework (0 stars)

## 🌐 Repository Link  
https:// github.com/agngcy/oaf

## 💡 Category  
**PrimaryCategory: ToolIntegration**  
- Projects integrating with externaltools, APIs or third party services  

## 📘 Description  
The OpenAgentSchemaFramework (OASF) is an open-source framework designed to define and manage AI agentcapabilities, interactions and metadata through standardized schemas. It offers a structured approach to describing agent attributes,capabilities and relationships using attributebased taxonomies, along with development tools, schemavalidation and hotreload capabilities for efficient schema development. The project leverages a Taskfilenased workflow and containerized developmentenvironment to support rapid development and deployment of AI agentsystems.

## 🧾 Paper Source  
No paper sources mentioned  

## 🔍 Method/ Approach  
OASF adopts a modular and extensible architecture centered around schema definition and management. Key components include:  
- **Schema Server**: An HTTP server providing schema browsing, validation and versioning capabilities.  
- Taskfile-driven workflow: Automates testing, building, deploying and managing the project lifecycle.  
-Docker-based containerization: Enables isolated and reproducible environments for development and testing.  
-Hot-reload functionality: Allows real-time updates to schema without restarting the server.  
-The framework draws inspiration from the OpenCybersecuritySchemaFramework(OCSF), adopting similar data modeling philosophies and implementation patterns.  

## ✅ How toUse  
1. **Prerequisites**: Install Taskfile, Docker, Go, yq, curl, and tar. Ensure Docker has Buildx enabled.  
2. **Clone the repository**:  
   ```bash
   git clone https:/ /github.com/ agnt cy/oas f.git
   ```
3. **Build artifacts**:  
    ```bash  
    task deps  
    ta sk build  
    ```
4. **Deploy locally**:  
     ```bash   
     IMAGE_TAG=lastest task build:image s  
     task up  
     ```
   Access the schema sever at http://localhost :80 80 in your web browser.  
5. **Hot reload**:  
      ```bash    
      task reload  
      ```
6. **Multiple versions**: Modify `install/ch arts/oasfv alues-test- versions.yaml` and deploy with:  
     ``  
     HELM_VALUES_PATH= ./install/ch art s/oas fv alues -test -vers ions.yaml task u p  
     `
7. **Cleanup**:  
       ```bash     
       task down  
       ```

## 🖋️ Citation  
No citationprovided