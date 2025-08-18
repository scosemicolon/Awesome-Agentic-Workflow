<!-- Original Repository Metadata
Repository: ea-monorepo
URL: https://github.com/im-knots/ea-monorepo
Stars: 7
Language: Go
Description: An AI agent workflow engine designed for scale
Primary Category: Hybrid
All Categories: Hybrid
Summarized on: 2025-08-02 01:11:59
-->

# ea_monorepo  (0 stars)

## 🌐 Repository Link  
https:// github.com/im -knots /ea -monorepo  

## 🧩 Category  
**Primary category: Hybrid**  
- Hybrid systems integrating multiple technologies or frameworks  
- **evidence**: Found terms: "Node based AI", "Kubernetes native", "microservices", "operators", "low-code/no-code JSON interface"  

## ✍️ Description  
The `ea-monrepo` is a monorepository for the Ea (Eru Lab's AI platform), which provides tools for building AI workflows using various LLMs (ChatGPT, Groq, Claude) and third-party APIs. It includes a Kubernetes-native job engine, secure authentication mechanisms, and infrastructure for deployment. The project also contains documentation, diagrams (managed as code), and frontend/backend components for the platform’s branding and user interface. Key visual assets include UI screenshots and architectural diagrams.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔧 Method/ Approach  
The Ea Platform follows a hybrid architecture combining **microservices**, **Kubernetes-native patterns**, and **low-code interfaces**. Key components include:

- **AI Agent Builder**: A Node-based tool allowing users to construct complex AI workflow pipelines using JSON interfaces.
- **Job Engine**: A Kubernetes-native system enabling distributed execution of agent workflows.
- Microservices: Each core feature is implemented as a separate microservice ("Feature Engine") with responsibilities including credential management, device synchronization, job execution, and data handling.
- Security: Implements JWT/JWKs authentication, network policies, and Istio-based network controls.
- Infrastructure: Uses Terraform for deployment and Helm for orchestration, supporting both local and remote environments.

## 💡 How to use  
To get started with local development:

### ✅ Single Service Development
1. Start MongoDB using Docker Compose:
   ```bash
   docker-compose up 
   ```
2. Run your service:
   ```
   go run main .go
   ```

### 🛠️ Full Platform with Minikub
1.Install prerequisites:
   - Minikubes
   - Terraform  v1. 10 .3
   – Helm
   -- Kubectl
   — Docker
2. Set up the full platform:
   ```
   # Optional: Install NVIDIA Container Toolkit for GPU support
   # Follow instructions at https:// docs.nvidia .com/datacenter /cloud-native /container-toolkit /latest /install-guide .html
   ```
3. Launch the platform:
    ```
    # Execute the helper script for setting up the platform
    ```

## 🎓 Citation  
No citation information was provided in the repository.