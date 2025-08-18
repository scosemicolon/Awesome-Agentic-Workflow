<!-- Original Repository Metadata
Repository: dagen
URL: https://github.com/distribute-dev/dagen
Stars: 23
Language: Go
Description: Agents and RAG workflows with little to no code
Primary Category: Tool Integration
All Categories: Tool Integration
Summarized on: 2025-08-01 13:09:11
-->

# dagen (<0 ⭕)

## 🌐 Repository Link  
https:// github.com/distributed-dev/dage

## ✅ Category  
**PrimaryCategory: ToolIntegration**  
- Projects integrating with externaltools, APIs or third party services  
- ** Evidence**: Found keyword: plugin  

## 📘 Description  
dagen is a framework for creating agents and Retrieval-Augmented Generation (RAG) workflows using minimal code, primarily through YAML configurations. It enables rapid experimentation with agent-based systems and R AG pipelines, supporting data import, embedding generation, and storage in vector databases. The project aims to simplify prototyping and deployment of AI-driven applications by providing extensible plugins for vector databases like DuckDB, L LM services like Ollma, and more. It also includes an HTTP server for exposing workflows as APIs.

## 🧾 Paper Source  
No paper sourcementioned  

## 🔍 Method / Approach  
dage leverages YAML-based configuration to define workflows, agents, and integrations with external services. Its architecture supports pluggable components for data import (e.g., files), vector database storage (e g., DuckDB), and LLM interactions (e. g., Ollam). The system allows users to extend functionality via custom plugins and integrates with external APIs or services. Planned features include observability with OpenTelemetry, enhanced plugin support, and advanced prompt templation. The framework emphasizes modularity, enabling users to transition from prototyping to production-ready applications.

## 💡 How toUse  
1. **Prerequisites**: Install Go  1 22 or higher.  
2. **Clone the Repository**:  
   ```bash
   git clone https:// github .com/distribute -dev/dagen.git
   cd dagen
   ```
3. **Build the Project**:  
    ```bash 
   go build
   ```  
4. **Run the Server**:  
     ```bash  
   ./dagen
   ```

5. **Configure Your Workflow**:  
      - Refer to the example config `ragoo yaml` for guidance.  
      This file demonstrates how to use documentation from Kubernetes the HardWay as sample data.  
6. **Customize Plugins**:  
       Add plugins for additional services, such as other vector databases or LLM providers.  
7. **Access the API**:  
        Once running, the HTTP server exposes workflows as endpoints, allowing integration with other systems.

## ⚙️ Citation  
No citation provid ed