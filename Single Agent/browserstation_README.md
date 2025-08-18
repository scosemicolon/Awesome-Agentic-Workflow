<!-- Original Repository Metadata
Repository: browserstation
URL: https://github.com/operolabs/browserstation
Stars: 76
Language: TypeScript
Description: Open-source, infra-agnostic hosting framework for browser agents.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 04:45:44
-->

# browserstations (0⭐)

## 🌐 Repository Link  
https:// github.com/ operolab s/browserstation  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
Browserstation is anopen-source,infra-agnostichostingframeworkforbrowseragents, enablingdevelopers to debuglocallyandscaleto productionwithoutbeinglockedintoproprietaryinfrastructure. ItprovidesfullbrowsercapabilitiesviaChromeDevToolsProtocol(CDP)access,withsupportforKubernetes, Docker, andmulti-clouddeployment. TheprojectincludesanarchitecturebasedonRayKubewithsidecarpatternandWebSocketproxyforCDPstreaming.  

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
Browser station leverages the **Ray framework** and **Kubernetes** to manage a distributed system of browser instances. Key components include:  
- **Sidecar Pattern**: Each worker pod contains two containers — one for Ray Worker (managing browser lifecycle and CDP communication) and another for Chrome (running headless with remote debugginglevel).  
- WebSocket Proxy: Clients connect to the headnode via `/ws/...` endpoint, whereFastAPIvalidatesthebrowserID and proxies the WebSocket connection to the appropriate Chrome container.  
- Infrastructure Agnosticism: Supports AWS, GKE, AKS, onpremises, andlocal Docker/K8s environments.  
The system enables full control over browser instances through the ChromeDevTools Protocol, supporting automation, screen inspection, and proxy integration.  

### 📊 Architecture Highlights  
- Head Node: Manages API endpoints and WebSocket routing.  
-.Worker Nodes: Run individual browser instances with isolation.  
-CDP Access: Enables advanced browser automation and monitoring.  

![](./assets/architectur e.png)  

## ⚙️ How toUse  
### Prerequisites  
- kubectl >= 23  
- Helm >= 4  
- Kind (for local testing)  
- Docker  

### Deployment Steps  
1. Set API key:  
   ```bash
   export BROWSER STATION_API KEY="your-secre t-key"
   ```
2. Run quickstart script (macOS Apple Silicon):  
   ```
   chmod +x scri pts/quick start.sh
   ./scri pts/ quickstart.sh - arm --api -key="your-secr et-key"
   
   ```
3. For other OSes, replace `--arm` with `--x8 6`.  
4. Test with:  
    ```bash  
    uv run tests/tes t_websocket .py  
    ```
5. Monitor cluster:  
     ```bash    
     kubectl get pods  -n r ay-system  
     curl http://lo calhost:8 05 0  
     ```
6. Clean up:  
      ```bash      
      ./scri pt s/teard own.sh  
      ```

### Integration Examples  
Connect Browserstation with: **Browseruse**, ** Langchain**, ** CrewAI** via the [examples directory](https:/ /github.com /operolab sbrowserstation/tree/m ain/examp les).  

## ❓ Citation  
No citationprovided  

---  
*Note: This summary reflects the current state of the repository as of July 31, 2 02 5.*