<!-- Original Repository Metadata
Repository: seage
URL: https://github.com/seage/seage
Stars: 12
Language: Java
Description: SEAGE (Search Agents) is a hyper-heuristic framework for metaheuristic collaboration.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 19:54:10
-->

# SEAG (0⭐)

## 🌐 Repository Link  
https:// github.com/seag/seag

## 🔍 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## 📘 Description  
SEAGEisaframeworkformetaheuristicc collaboration. It provides tools for running and comparing different optimization algorithms such as Genetic Algorithms and Tabu Searches on various problems like Traveling Salesperson Problem (TSPTSP) and Satisfiability Problems (SAT). The framework supports multiple databases including H2 and PostgreSQL for storing and analyzing experimental results.

## 🧾 Paper Source  
No paper sourcementioned

## 💡 Method/ Approach  
SEAG is built around a modular architecture that allows users to easily configure and execute different metaheuristics on specific problems. The framework includes scripts for building, running, and managing experiments. It uses command-line interfaces to interact with the system, enabling users to specify algorithms, input problems, and parameters. Results are stored either in an embedded H2database or a PostgreSQL database, allowing for detailed inspection and analysis through tools like pgAdmin.

## ✅ How toUse  
1. **Build the Project**:  
   ```bash
   ./scripts/build.s h
   ```

2. **Run the Launcher**:  
    ```bash  
    ./scripts/r un.sh
    ```

3. **View Implemented Features**:  
     ```bash   
     ./scripts/ru n.sh info  
     ```

4. **Detailed Info on Specific Problems**:  
      ```bash    
      ./scripts/runtime.sh details-p SAT
      ```

5. **Execute Experiments**:  
       - For TSP with Genetic Algorithm:  
         ```bash        
         ./scripts/experiment-appro ach -a Geneti cAlgorithm - i TSP :berlin 52-t 1 0-n 1o
         ```
        - For SAT with Tabu Se arch:  
          ```bash          
          ./scripts/exp eriment-approac h -a Ta buSearch - i SAT: uf20 -01-t  1 o-n  0  
          ```

6. **Inspect Results**:  
  - Using H2 Database:  
    Run the H2 JAR file with the JDBC URL pointing to the local database.  
    Example:  
      ```
      java -jar s eage-launche r/build/install /seage-launcher/lib /h2- *.jar
      ```
    - JDBC URL: `jdbc:h 2:<pathtoseage>/ output/seage .local.h2`  
    - Username: `sa`  
      Password: Empty  

  - With PostgreSQL:  
     Set environment variables for DB connection and run the experiment script.  
     Example:   
       ```
       DB_USER= <username> DB_PASSWORD= <password> DB_URL= "jdbc:postgre sql://<ser ver>/se age" ./script s/run.sh experim ent-sin gle-rando m -a T abuSearch-i SAT: u f20-o1 - t 1O -n lO
       ```

7. **Docker Support**:  
 - Start containers for PostgreSQL and pgAdmin:  
   ```
   docker compose up databa se pgadmin  
   ```
 - Run experiments with PostgreSQL:   
   ```
    DB_URL=" jdbc:postgresql:/ localhost:2 54 32 /se ag e" ./sc ripts/run.sh ex periment-s ing le-ra ndom -aTabuSe arch -i SA T:uf 2 0- 01- t  2 -n10  
  ```
 - Access results via pgAdmin at http://loc alhost:2908 0 with credentials:  
  Username: seag @seage .org  
  Password: se ag e  
  Database password: se age  

8. **Quick Run Command**:  
 ```
 DB_URL=j dbc:postgresql:/// snoopy.l an:1 5 43 2/se ag e ./seag re port
 ```

## 🖋️ Citation  
No citationprovided