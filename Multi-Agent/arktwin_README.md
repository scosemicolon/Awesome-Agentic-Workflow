<!-- Original Repository Metadata
Repository: arktwin
URL: https://github.com/arktwin/arktwin
Stars: 45
Language: Scala
Description: Distributed Multi-Agent Messaging Framework
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 07:42:32
-->

# ArkTwins: DistributedMulti-Agent MessagingFramework (0⭐)

## 🌐 Repository Link  
https:// github.com/ ark t win / ark t w in  

## 🧩 Category  
**PrimaryCategory: Multi-Agent**  
- Multi-Agent systems withmultiple AI entitiesworkingtogether  
- ** Evidence**: Foundkeywords:multi-agent, distributed,messagingframework,co-simulation,digitaltwins  

## ✍️ Description  
ArkT win is a distribut ed messaging frameworkdesigned to connectvarious agent-basedsoftware, suchas trafficsimulators,pedestriansimulators,virtual cameravideogenerators,virtualrealitydevices, etc. Itsprimaryapplicationsarecity-scaleco-simula tionsanddigital twins. The frameworkconsistsoftwo modules:Center andEdge. ArkT win Center isa messagebrokerwithnetworkcullingforhandlingalargenumberofagenttransformmessages. ArkTw in Edgeisdeployedasa sidecarforeachagent-basedsoftware. It handle s coordinate transformationandtimecorrection,normalizingthespatiotemporaldefinitionsacrosseachsimulator.  

## 🔍 Paper Source  
No paper sourcementioned  

## 💡 Method/ Approach  
ArkTw in uses a distributedarchitecture withtwo main components:  
1. **ArkT w in Center**: Acts as a messagebroker that managescommunicationbetweenagents. It supportsgRPCprotocol for high-performance messaging and includes features like networkculling to optimize performance at scale.  
2. ** ArkT w i n Edge**: Deployed as a sid ecar alongside agent-based softwa re. It provides services such as coordinate transformation, time synchronization, and normalization of spatial-temporal data. It also exposesREST APIs for integration with external systems.  

Communication between Center andEdge occurs overgRPC, while agents can connect through REST APIs provided byEdge. The system supportsOpenAPI generation for documentation and monitoring purposes.  

The framework is built using Scala, with support for Docker and JAR deployment. It leverages tools like sbt for building and Node.js for frontend components.  

Key features include:  
- Support for city-scale simulations and digital twin environments  
- Network culling in the Center module for efficient message handling  
- Time synchronization via NTP servers  
- REST and gRPC interfaces for flexible integration  
- Prometheus exporters for metrics collection  
- Documentation and openAPI generation capabilities  

## ⚙️ How toUse  
### Installation & Setup  
#### Using Docker  
1\. Checkout a release tag:  
```bash  
git checkout "<release tag>"  
```

2\. Build the Center and Ed ge containers:  
```
docker build --target center -t ark twin-center docker/cent er.dockerfile  
docker build--target edge -t arc tw in-edge docker/edg e.dockerfile
```

#### Using JAR  
1\ Install prerequisites:  
   - Java DevelopmentKit (e.g., Eclipse Temur in 2 1 LTS)  
   – sbt (Scala build tool)  
  - Node.js (e. g., v2 2)  

2\. Checkout release tag and build:  
 ```bash  
 git checkout "<rel ease tag>"   
 cd ark t wi n  
 sbt center/ass embly  
 sbtv iewer/pack age edge/ass embly  
 ```

### Running  
#### Docker  
- Center:  
  ```
  docker run [--networ k host |-p  2336 :23 36 ] [-v $ (pwd )/cente r.conf:/et c/opt/ ark tw in/center.c onf] ark t in-center [arg ]...
  ```

- Edge:  
 ```
 docker run[--network host |- p 2737 :27 37 ] [- v $(pwd ) /edge.conf :/etc/opt /arkt win/edge.con f] - e ARKT WIN_CENTER_STATIC_ HOST=<CENTER_H OST> ark t wins-edge
 ```

#### JAR (Command Line)  
- For Center:   
  ```
 java - Dconfig.file =center.conf - XX:+Use ZGC - XX: +ZGenerat ional - jar arkt win-center.jar
  ``

- For Edge:   
 ```
 ARKT W IN_CENTER_STATIC_H OST=<CENTER_ HOST> java -Dconfig.f ile= edge.conf -XX: +UseZ GC -XX :+ZGenera tional -jar ark t wine-edge.jar[arg ]...
 ```

Optional Edge Commands:  
 - `docs` - Serve only documentation endpoint  
 - Generate OpenAPI YAML files for Center or Edge endpoints  

### Configuration Example (Python)  
To configure coordinate system:  
`requests.post ("http://localho st:27837 /api/ed ge/config/coordi nate", json=[...]`  

### Endpoi nts  
Default endpoints:  
| Module         | Role               | Endpoint                          |  
|----------------|--------------------|-----------------------------------|  
| Center         | gRP C Server       | localhost :22 3 6                |  
 | Center         || HealthCheck        | http://localhost :2  33  6/hea lth |  
  | Center          | PrometheusExporter | http ://localhost : 2   3   6/metric s |  
   | Edge            | REST AP I Server   | localhost  :2  23  7/api /      |  
    | Edge           | RESTDocs           | http: //localhost :   2    2     3    7/docs / |  
     | Edge             | HealthCheck         | http:/ /localhost :    3     2 /health |  
      | Edge              | PrometheusExporte r | http:///localhost :     7/metric  s |  

## 👨‍💻 Citation  
No citationprovided