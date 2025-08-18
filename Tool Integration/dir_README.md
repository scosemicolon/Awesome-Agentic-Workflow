<!-- Original Repository Metadata
Repository: dir
URL: https://github.com/agntcy/dir
Stars: 98
Language: Go
Description: Distributed Announce and Discovery of Multi-Agentic-Systems
Primary Category: Tool Integration
All Categories: Tool Integration, Multi-Agent
Summarized on: 2025-08-01 03:24:01
-->

# Agent Director (0 stars)

## 🌐 Repository Link  
https:// github.com/agngcy/dir  

## 🧩 Category  
**Primary category: Tool integration**  
- Projects integrating with external systems, APIs or third party services  
- **Key evidence**: Found keyword 'plugin' indicating extensibility through pluggable modules  

## ✍️ Description  
Agent Directory (Dir) is a distributed P2P platform for publishing, exchanging, and discovering AI agent metadata. It enables building, storing, and querying agent descriptions using standardized data models. The system integrates with OASF for agent description standards and CSIT for CI/CD pipelines. Key capabilities include secure data sharing, attribute-based discovery, and multi-language SDK support.

## 📘 Paper Source  
No paper sources mentioned  

## 🔧 Method/Architecture  
The system employs a modular architecture with distinct components:  
- gRPC API layer for data modeling and service communication  
- CLI tools for development workflows  
- Plugin system for extending agent data processing  
- Distributed network for agent discovery and storage  
- Security mechanisms ensuring data integrity and ownership  
- CI/CI infrastructure for automated testing across environments  

## 💡 How to use  
1. **Prerequisites**: Install Taskfile, Docker, and Go 1.18+  
2. **Clone repo**:  
   ```bash
   git clone https:/ /github.com/ agnt cy/dir
   cd dir
   ```
3. **Initialize**:  
    ```bash  
    task deps
    ```
4. **Build**:  
     ```bash   
     task build
     ```
5. **Test**:  
      ```bash    
      task test:u nit
      task t est:e2 e
      ```
6. **Deploy**:  
       - With Taskfile:  
         ```bash        
         task server:start  
         ```
       - Via Helm:  
          ```bash           
          helm pull oci: //ghcr.i o/agnt cy/d ir/helm -charts/dir --vers ion v0 .2. 0  
          helm upgrade --i nstall dir oci://ghcr. io/agntc y/dir/hel m-charts/d ir --version  v0 2.   0 
          ```

## 🖋️ Citation  
No citation information provided