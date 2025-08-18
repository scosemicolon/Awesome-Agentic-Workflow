<!-- Original Repository Metadata
Repository: SQL-Server-Multi-Thread
URL: https://github.com/jobbish-sql/SQL-Server-Multi-Thread
Stars: 29
Language: TSQL
Description: A framework to do multi-threading in T-SQL using SQL Server Agent jobs.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 11:06:03
-->

# SQL Server Multi-Threaded Agent Job Framework (0⭐)

## 🌐 Repository Link  
https:// github.com/jobbysh-sql /SQL- Server-Multi -Thread  

## 🧩 Category  
**PrimaryCategory: Database Management System (DBMS) Tools**  
- **Subcategories:**  
  - SQL Server Utilities  
  – Multi-threading & Parallel Processing  
  — Job Scheduling & Automation  

## ✍️ Description  
This repository provides a framework for managing multi-thread execution across SQL Server Agents, specifically tailored for Azure_SQL_Managed_Instance and on-premises SQL_Server_2008_SP2+. It enables parallel processing of tasks such as maintenance operations on clustered columnstores by abstract away the complexity of managing multiple Agent jobs. The framework includes stored procedures for task orchestration, concurrency control, and automated cleanup.

## 📘 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔧 Method/ Approach  
The framework uses a **parent-child stored procedure** model to manage concurrent execution of tasks across multiple SQL Agent jobs:

- **Core Features:**  
   - Parent stored procedure initiates the workflow.
   - Child procedures handle individual tasks and reschedule to distribute work evenly across schedulers.
   – Cleanup procedure terminates all child processes upon reaching a predefined time limit.
   — Concurrency control via `@max_CCT_alter_jobs_count` limits the number of simultaneous child jobs.
   • Error handling and validation ensure robustness during execution.

- **cci_maintenance Module:**  
    - Implements multi-thread maintenance for clustered column stores.
    - Allows customization of maintenance priorities and decisions (REORGANISE vs. REBUILD).
    - Supports parallel execution of queries against row group statistics.
    — Maintains historical records for future optimization.

## 💡 How toUse  
### Installation Steps:
1. **Run Core Stored Procedures:**
   ```sql
   EXEC sp_Agentjobmultithread;
   ```
2. **Create Supporting Tables:**
    ```sql 
    USE [master];
    GO
    EXEC xp_cmdshell 'cd C:\path\to\cci_maintenace && sqlcmd -S .\SQLEXPRESS -i CCI_Reorg-Rebuild_Tabels.sql';
    ```

3. **Execute Maintenance Task:**
```sql
EXEC [dbo]. [CCIReorganizeAndRebuilt] 
@CCI_inclued_database_name_lis = N'YourDatabaseName',
@max_cci_alter_job_count =2,
@max_minutes_torun =60;
```

### Example Usage:
For demonstration purposes, the `demo` folder includes stored procedure calls that simulate workloads using checksum calculations.

## ⚙️ Citation  
No citation information was provided in the repository.