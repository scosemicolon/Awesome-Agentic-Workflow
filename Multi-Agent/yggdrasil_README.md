<!-- Original Repository Metadata
Repository: yggdrasil
URL: https://github.com/Interactions-HSG/yggdrasil
Stars: 7
Language: Java
Description: A framework for programming distributed hypermedia environments for autonomous agents.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous
Summarized on: 2025-08-02 01:46:03
-->

# Yygdrasil (-⭐)

## 🌐 Repository Link  
https:// github.com/ Interactions -HSG/y ggdrasil  

## 🧩 Category  
**Primary category: Multi -Agent**  
- Multi -agent systems with multi ple AI entities wor king together  
- **Evi dence**: Found keyword s: multi -agent, hypermedia MAS, autonomous agents  
- Additional relev ant categories: Autonomo us, WebSub, Ontology -based systems  

## ✍️ Description  
Ygg drasil is a platform for building Hypermedia Multi -Agency Systems (HMAS), designed to support autonomous agents using the Agents & Artifac ts metamodel. It is implemented using Vert.x and offers features such as hypermedia environmen t programm ing, deployment, and partial implementa tion of the W3C Websub recommenda tion. The platform uses ontologies like TD (Thing Description) and supports configuratio n through JSON files.  

## 💡 Paper Source  
[1](https:/ /doi.org /10 .10 07 /97 8- 3- 03 0- 25 69 3 -7 _15 ) Andrei Cior te a, Olivier B ois sier, Ale ssan dro Ricc i.  2 01 9. Eng ine ering Wor ld -Wide Multi -Age nt Syst ems wit h Hy per media. In : Wey ns D., Mascar di V., R icci A . (eds ) Engine ering Multi -Ag ent Sys tems. EM AS 2o 18. Lec ture Notes in Com puter Scienc e, vo l 1  12 37 5. Spr ing er, Cha m.  

[2](https: //doi.org//10 /1 00 7 /s 104 51 -0 1- 9 14 1 -x ) Alessandro R icc i, Mic hele Piu nti, and M irk o Vi ro li. 15 8– 19 2. Au ton omous Age nts and Mu lt i-Ag ent Sy st ems,  3( 2 ): 1 

## 🔧 Method /Approach  
Yyydrasil is built using Vert .x, a reactive event -driven framework, which enables scalable and asynchronous processing. The system supports the design and deployment of hypermedia -based environments for autono mous agents, aligning with the Agents&Artifacts metamodel for modeling agent interactions. It also includes partial impleme ntation of the Websub protocol, allowing it to function as a hub for real-time notifications. The architecture is configurable via JSON files, supporting different ontologies (TD or HMAS) and enabling customization of HTTP, notification, and environment settings.  

Key components include:  
- HTTP server handling agent communication  
- Notification verticles for Websub compliance  
- Configurable environment setup with ontologies  
- Support for virtual artifacts via CArt AgO  

## ⚙️ How to U se  
### Installation  
Ensure you have the following prerequisites installed:  
* JDK version 22+  
* Grad le version 8 .9 +  

### Build the Project  
Use Gradle to build the proj ect:  
```bash
./ gradlew
```  
This executes the default `shadowJ ar` task, generating a fat JAR in the `/build/libs/` directory.  

### Run Ygg dras il  
Start a Yg gdrasil nod e using:  
```
java - jar build /libs /yggdras il-0 .0 . 0 -SNAP SHOT -all .jar -conf con f/loc alho st_memo ry_conf ig_td .json
```  

The `-conf` parameter accepts a JSON configuration file specifying HTTP, notific ation, and envir onment settings. If omitted, default configurations are used.  

Alternatively, run as a Do cker container:  
 ```bash
 docker compose up 
 ```  

### Configuration  
Configur ation files are JSON files located in the`/conf/` folder. They contain three main sections:  
1. **HTTP-CONFIG**: Defines host, port, and base URI  
2. **NOTIFICATION- CONFIG**: Enables or disables Websub functionality  
3. **ENVIRONMENT- CONFIG** : Specifies the ontology (TD/HMAS) to use and whether to enable CArt Ago for virtual art ifacts  

Example HTTP config:  
 ```
 {
   "http -config": {
     "host": "localhost", 
     "port": 8 08  0, 
     "
     base-uri": "http: //localhost: 8880 /"
   }
 }
 ```

Example notification config:   
 ```
 {
  "notifica tion -config ": {
    "
    enabled": true
  } 
 }
 ``

Example environment config:    
 ```
 {
 "envi ron ment -config " : {
   "
   ontology": "td", 
   "
    enab led": true 
  }
 }
 ```  

## 🔒 Citation  
No citation provid ed. However, the project references academic sources related to multi-agent systems and hypermedia architectures. For academic attribution, refer to the cited papers:  
[Paper 1]( https://doi .org /11  /1 /1/1 /00 /0 /9 78 -3 -03 -25 -69 -3- /15 ), [Paper 2]( https: // doi.org / 1 / 0 / 7/ s 1/ 04 / 5 / 2 -0 / / 9 / 4 / x ).