<!-- Original Repository Metadata
Repository: agentcontrolplane
URL: https://github.com/humanlayer/agentcontrolplane
Stars: 125
Language: Go
Description: ACP is the Agent Control Plane - a distributed agent scheduler optimized for simplicity, clarity, and control. It is designed for outer-loop agents that run without supervision, and make asynchronous tool calls like requesting human feedback on key operations. Full MCP support.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 02:16:11
-->

# ...snippet... (⭐ 0)

## 📘 Repository Summary

## 🔖 Repository Link  
https://.github.com/humantlayer/agentscontrolplane  

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  
- **Evidenc**:Foundkeywords:inference,toolcalls,long-livedagents  

## ✍️ Description  
The **Agent ControlPlane (ACP)** is a **cloud-native orchestrators for AI agents** built on **Kubernetes**, designed to manage **long-lived, outer-loop AI agents**, enabling **asynchronous execution** of both **LLMs inference** and **long-running toolcalls**. The system emphasizes **durability, reliability, and simplicity**, incorporating principles from **12-Factor Agents** for managing asynchronous interactions such as **human communication** or **agent delegation**. It provides a framework for defining **LLMS, agents, tools, tasks, and tool calls**, allowing complex workflows involving multiple agents, humans, and external services.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the documentation.  

---

## 🔧 Method/ Approach  
The ACP follows a **K8s-based orchestration model**, leveraging **custom resources definitions (CRDs)** to define and manage agent-related entities such as:

- `LLM`: Defines the language model provider, API keys, and parameters.
- `Agent`: Combines an Llm with a system prompt and list of tools.
- **Tasks**: Represent user messages and current context windows for agents.
- ToolCalls: Track individual tool invocations made by agents.

The system allows for **asynchrony**, supporting features like:

- Delegation to sub-agents
- Human approval workflows
- Integration with external tools via MCP servers
- Support for multiple language models (e.g., OpenAI, Anthropic)

It uses **Kustomize** and YAML manifests to deploy components into a Kubernetes environment, making it easy to scale and manage across clusters.

---

## 🛠️ How toUse  
### Prerequisite  
Ensure you have the following installed:

- kubectl
- kind (for local Kubernetes cluster)
- Docker

### SetupLocalCluster  
```bash  
kind createcluster  
```

Add your OpenAPI key as Kubernetes secret:

``` bash  
kubectl createsecretgenericopenai \  
  --frameliteral= OPENAI_ API_KEY=$ OPENAI _API_KEY \  
--namespace=default  
```
### DeployACP  
Run the following command to deploy the latest version of ACP:

``` shell  
kubectl apply-f https:// raw.githubusercontent.com / humanlayer / agentcontrolplane / refs / heads / main / acp / config / release / latest.yaml  
``

Optionally, install specific versions:

```shell  
kubectlapply-f https: // raw.githubusercontent. com / human layer / agent control plane / refs/heads / main/ acp/config / release/v0 .1 .0.yaml  
```  

### CreateFirstAgent  
Define an `LLMs` resource:

```yaml  
apiVersion : acp . humanlayer . dev / v1alpha  
kind : LLM  
metadata :  
  name : gpt -4o  
spec :  
provider : openai  
parameters :  
model : gtp-40  
apiKeyFrom :  
secretKeyRef :  
name : open ai  
key : OPENAI API KEY  
``  

Apply the configuration:

```  
kubectl appl y -f -  
`` 

Verify the deployment:

```   
kubectl getllm  
``  
Expected output:  
`` NAME PROVIDER READY STATUS  
gpt - 4o openai true Ready  
``  
  
---

## ⚙️ Citation  
No citation information was provided in the repository.  

---  
Let me know if you'd like further details about the architecture or specific use cases.