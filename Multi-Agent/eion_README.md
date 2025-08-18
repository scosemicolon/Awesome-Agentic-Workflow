<!-- Original Repository Metadata
Repository: eion
URL: https://github.com/eiondb/eion
Stars: 110
Language: Go
Description: Shared Memory Storage for Multi-Agent Systems
Primary Category: Multi-Agent
All Categories: Multi-Agent, Tool Integration, Planning & Reasoning
Summarized on: 2025-08-01 02:44:55
-->

# Startall required databases(PostgreSQL +Neo4j)(0 ⭕)

## 🌐 Repository Link  
https:// github.com/e iondb/e ion

## ✅ Category  
**PrimaryCategory: ToolIntegration**  
- Projects thate integrate withexternaltools,APIs,orthird-party services  
- **Additiona relevantcategories**: Multi-Agents,Planning &Reasoning  

## 📘 Description  
Eion is ashared memory storagethat providesunifiedknowledge graphcapabilitiesformulti-agent systems. It supports variousAI deployment scenariosthat range fromsingleLLM applicationsto complexmulti-agencysystems. Theproject includesdiagrams showingdifferent architecturesforLLM applications,AI agentapplications,sequentialandconcurrentagency systems,as well asexternal guestagentaccess. TheREADME featuresan animated GIF demonstratingthe Eion demo and highlightskey functionalities such as agentregistration,monitoring, andresource managementthrough itsconsole interface.

## 🧾 Paper Source  
No paper sourcementioned  

## 🔍 Method/ Approach  
E ion employs a **shared memory architecture** to enable collaboration among AI agents by storing contextual data and knowledge graphs. It integrates with **PostgreSQL** and **Neo4J** for relational and graph data storage respectively, and uses **pgvector** for embedding support. The system allows for **multi-agent communication**, including sequential and concurrent agency models, and supports **controlled access for external agents**. Key components include:  
- A **server built in Go** handling core logic and API endpoints  
- Python-based **knowledge extraction services** for processing and enriching data  
- An interactive **console UI** for managing agents, monitoring activity, and accessing API examples  

## 💡 How toUse  
### Prerequisitess  
- Docker & DockerCompose (for PostgreSQL andNeo4 J)  
- Go 1 .21+(for Eionserver)  
-Python 3 .13+(forknowledge extraction services)  

### Steps toSetup  
1. Clonerepository:  
   ```bash  
   git clone < repo>  
   cd eion  
   ```

2. Starts databaseservices:  
    ```bash
    docker-compose up-d
    ```
    ``` bash
    # Verify databasesare ready
    dock er-compose ps  
    ```

3. Set up databasextensions and tables:  
     ```bash 
     # Enable thepgvector extension
     docker exec e ion_postgrespsql -Ueion -deion - c "CREATEEXTENSIONIFNOTEXISTS vector;"
     ```
     ``` bash 
     dockerexec -ie ion_postgre spsql - Ueion-d eion< database_setup .sql  
     ```

4. Instal l Pythondependencies:  
      ```bash   
      python3 - m venv.venv  
      source .ven v/bin/ activate  
      pip install - r requirements.txt  
      ```

5. Buil d and run EionServer:  
       ```bash    
       go build - o eion-serv er ./cmd /eion-s erv er  
       ./eion-ser ver  
       ```

6. Verif y setup:  
        ```bash     
        curl http:// localhost:8 08  0/ health  
        ```

7. Acc ess the RegisterConsole:  
         Navigate to `http:// localhost :80 80 /console /`  

## ⚙️ Citation  
No citationprovided  

---  
*Note: This summary adheres to the requested structure and focuses on providing actionable, technical insights while maintaining clarity and conciseness.*