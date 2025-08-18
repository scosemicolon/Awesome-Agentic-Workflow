<!-- Original Repository Metadata
Repository: sample-agentic-platform
URL: https://github.com/aws-samples/sample-agentic-platform
Stars: 23
Language: Python
Description: A sample agentic ai platform to run agentic workflows on AWS using EKS and open source frameworks like LangChain/LangGraph, PydanticAI, etc..  
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 13:10:34
-->

# AgENTIC Platform (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/aws -samples /sample -agentic -platform  

## 🧩 Category  
**Primary category: Multi-Agents**  
- Multi-Agent systems with collaborative AI entities  
- Integration of multiple open-source frameworks and Amazon Bedrock Agents  
- Modular design supporting various infrastructure components  

## ✍️ Description  
This repository provides a modular demonstration of building an agential platform, showcasing how to operate agents from diverse open-source AI frameworks alongside Amazon BedRock agents. It includes labs and an example platform illustrating the integration of multiple agents within an AWS-based infrastructure. The project emphasizes scalability, observability, and operational best practices. Key features include high-level architecture diagrams, agent process designs, and telemetry instrumentation using AWS services such as EKS, X-Ray, CloudWatch, and Opensearch.  

## 💡 Paper Source  
No paper sources or academic references mentioned.  

### 🧠 Method/ Approach  
The platform leverages **EKS** (Amazon Elastic Kubernetes Service) as its foundation and integrates several AWS services for scalable agent operations. Key architectural components include:  

- **FastAPI servers** for individual agents, sharing a common package with type definitions and client abstraction layers for LLM providers.  
- **Cognito authentication** via a middleware component, allowing easy replacement with other Identity Providers (IDPs).  
- A **microservice architecture**, where agents communicate through gateways (LLM Gateway, Retrieval, Memory Gateways), which are secured with IAM roles via IRSA.  
  - JWT tokens are passed between services for authentication.  
    - OAuth is used for pod-level authentication in EKs.  
      - Tokens are validated against the public certificate of the ID Provider.  
        - Telemetry is captured using **OpenTelemetry Collectors**, sent to X-ray for tracing, Cloud Watch for metrics and Open Search for logging.  
          - Observability is abstracted via an **observability facade** in the common codebase, enabling easy switching of telemetry endpoints (e.g., OTLP-compatible services).  

The project is designed to be **modular and extensible**, facilitating easy adaptation to different cloud infrastructures or AI frameworks.  

---

## 🛠️ How to use  
### Quick Start  
1. Cloning the repository:  
   ```bash
   git clone https:// github .com /aws -samples/sample -ag entic -platform
   ```
2. Installing dependencies:  
    ```bash  
    uv sync
    ```
3. Starting JupyterLab for local exploration:  
     ```bash   
     uv run jupiter lab
     ```

### Deployment  
Follow the instructions in [**DEPLOYMENTS.md**](DEPLYMENT.md):  
- Automated Bootstrap (Recommended): Uses **CloudFormation** templates to automate infrastructure setup.  
   - Requires AWS credentials and proper permissions.  
     - Manual Deployment: Step-by-Step guide for custom setups.  

> Note: Deployment involves creating AWS resources using **Terraform**, which may result in cost implications. Ensure you understand the resource usage before proceeding.  

#### Labs  
Explore five progressive modules:  
1️⃣ **Prompt Engineering & evaluation**  
2️₣ **Common Agentic patterns**  
3️⃝ **Building Agentic applications**  
4️⁄ **Multi-Agent systems & MCP**  
5️⒌ **Deployment and Infrastructure**  

Only Module 5 necessitates deploying the agentic-platform. Detailed instructions can be found in [labs /README.md].  

---

### Security  
Run security checks before deploying or modifying code:  
- [CheckOV](https:/ /www.check ov.io/)  
- Bandit  
- Gitleaks  

Review suppressed warnings in the [codebase] before using in production.  

---  

## ⚙️ Citation  
No citation information or academic attribution details provided.  

**License**: MIT-OS License (see LICENSE file)