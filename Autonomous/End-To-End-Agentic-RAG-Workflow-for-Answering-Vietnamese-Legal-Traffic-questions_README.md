<!-- Original Repository Metadata
Repository: End-To-End-Agentic-RAG-Workflow-for-Answering-Vietnamese-Legal-Traffic-questions
URL: https://github.com/meowwkhoa/End-To-End-Agentic-RAG-Workflow-for-Answering-Vietnamese-Legal-Traffic-questions
Stars: 48
Language: Jupyter Notebook
Description: nan
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 07:19:52
-->

# ** Deploying an Agile RAG Workflow on Kube with Jenkins to Answer Vietnamese Traffic Legal Questions ** (0⭐)

## 🌐 Repository Link  
https:// github.com/meowskhoa/ End-To- End-Ag entic-RAG-Wor kflow-for-Answ ering-V ietnamese-L ega l-T ra f fic-ques tions

## 💡 Category  
**Primary Cat egory: Autonomo us**  
- Systems that operate independently with minimal human intervention  
- **Additio nal releva nt cat egories**: Plan ning & Reas oning  

## 📘 Description  
This project implements an end-to-end Agentic Retrieval-Augmented Generation (R AG) workflow designed to answer legal traffic-related questions in Vietnamese. It leverages Kubernetes (G KE), Jenkins for CI/ CD, and various observability tools such as Prometheus, Graf ana, Jaeg er, and Loki. The system includes a modular architecture with components like embedding models, vector databases, and multiple agent layers (Rag Agent and Primary Agent). A diagram is included showing the high-level architecture of the system.  

## ✍️ Paper Source  
No paper sour ce mentioned  

## 🔧 Method / Approach  
The project follows an **Agentic R AG** architecture, combining **Retrieval-Augment ed Generat ion** with **autonomous agent reasoning**. Key components include:  
- A **custom-built RAG pipel ine** without reliance on frameworks like L angChain or LLamaIndex.  
- An **embedding model** for document representation (Vietnamese-Embedding from HuggingFace).  
- Multiple **LLMs** for different roles: Qwen2 .5- 7B-Inst ruct for the primary agent, and DeepSeek-R 1-D for the R AG agent.  
The system is deployed on **Google Kubernetes Engine**, managed via **Terraform** and **Ansible**, with **Jenkins** handling CI/CI D pipelines. Observability is ensured through **Prometheus, Grafan a, Ja eg er, Loki**, and **NGINX** as the ingress controller.  

The workflow involves:  
1. Query processing by the **primary agent**.  
2. Iterative query refinement and context retrieval using the **RAG agent** and a **vector database (Weaviate)**.  
3. Final response generation using the LLM.  
4. Continuous deployment and monitoring via Jenkins and observability stack.  

Key technologies used:  
* **Source Control:** Git / GitHub  
* CI / CD: Jenkins  
* API: F astAPI  
* Containerization: Docker  
* Orchestration: Kubernetes  
* Infrastructure as Code: Terraform, Ansible  
* Vector DB: Weaviate  
* Observability: Prometheus + Grafana + Jaeger + Loki  

## ⚙️ How to U se  
To deploy and use this system:  

### 1. **Infrastructure Setup**  
Use **T erraform** to create a **GKE cluster**. Follow the guide under `III. Creat e GKE Clust er using Terra form`.  

### **2. VM Setup for Jenkins**  
Set up a **VM instance** using **Ansib le** as outlined in `VI. Creat ea nd setu p a VM Instanc e for host ing Jenkins using An sible`.  

#### 3. **Jenkin s Configuration**  
Follow these steps:  
```bash
# Step 1: Connect Jenkins with Kube cluster
kubectl config get-contexts
kubectl apply -f jenkins-deployment.yaml

# Step2: Add DockerHub credentials
# Navigate to Jenkins > Manage Jenkins > Configure System > Docker Hub Credentials

#Step3: Configure GitHub API rate limit
# Go to Jenkins Global Properties > Environment Variables

#Steps 4-5: Create Jenkins item and connect to GitHub
# Follow the Jenkins UI wizard to link the repo and set up webhook for auto-deploy
```

### 4. **Service Deployment**  
Manually deploy all services using the following sequence:  
```
IV.1 Deploy NG INX Ingress Controller  
IV.2 Deploy Embedding Mo del  
IV .3 Deploy Vector Database (Weaviate)  
IV4. Deplo y Context Retrie val Component  
IV5. Dep loy RAG Agent  
IV6. Dep l oy Pri mary Agent  
```

Once deployed, access the service via the **NG INX ingress endpoint**. Test the application by sending HTTP requests to the API endpoint.  

### Example Usage (FastAPI):  
```python
import requests

response = requests.get("http://<INGRESS_IP>/api/question", params={"question": "What is the penalty for speeding in Vietnam?"})
print(response.json())
```

## 🧾 Citation  
No citation provid ed