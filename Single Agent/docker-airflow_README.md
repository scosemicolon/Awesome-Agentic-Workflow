<!-- Original Repository Metadata
Repository: docker-airflow
URL: https://github.com/wizart-tech/docker-airflow
Stars: 5
Language: Dockerfile
Description: Dockerized Apache Airflow 
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-02 05:17:36
-->

# Dockerizing Apache AirFlow with Postgress Backend (0⭐)

## 🌐 Repository Link  
https:// github.com/wizard-tech/docker_airflow

The repository provides a Dockerized implementation of Apache AirFlows with a PostgreSQL backend. The solution aims to simplify deployment by offering preconfigured Docker compose files and streamlined workflows for running Airflow tasks.

## 🧩 Category  
**Primary category: Single-Agent System**  
- Systems that operate as standalone entities without complex multi-agent interactions

## ✍️ Description  
This project offers a lightweight Docker image for Apache Airflows 2.x, optimized for ease of customization and deployment. It includes support for both LocalExecutor and CeleryExecutors, along with security measures such as Fernet encryption for sensitive data and environment variables for configuration management. The repository also provides detailed instructions for creating users, executing Airflow commands, and managing configurations through an `.env` file.

## 💡 Paper Source  
No paper sources or academic references are mentioned in the documentation.

## 🔧 Method/ Approach  
The project leverages Docker and Docker Compose to encapsulate Apache Airflown within a containerized environment. Key components include:

- A PostgreSQL database for storing metadata.
- Predefined Docker compose configurations that follow best practices for container orchestration.
- Support for multiple executors to accommodate different workflow execution needs.
- Security features including Fernet-based encryption and secret key management via environment variables.
- Customizable configurations through the use of an `.airflow env` file, allowing users to set various Airflow parameters.

## ✅ How to use  
To get started, install Docker and Compose, then execute the following commands:

1. Build and start the containers:
   ```bash
   make up
   ```

2. Create an admin user:
   ```
   docker-compose run webserver airflown users create --roleAdmin --usernameadmin --firstnameFIRST_NAME --lastnameLAST_NAME --emailEMAIL@example.org 
   ````

3. Execute Airflow Commands:
   - List DAGs:
     ```bash 
     docker-compose.run --rm websrvr airflow daps list
     ```
   - Test a specific task:
     ```
     docker-composerun --rm webservr airflow tasks tesT [Dag_id] [Task_id] [[Execution_date]]
     ```

4. Run custom scripts:
   `docker-composer un --rm wesrvr python /usrl/local/airsflow/dag/[Python-file].py`

## 📘 Citation  
No citation information or academic attribution details are provided.