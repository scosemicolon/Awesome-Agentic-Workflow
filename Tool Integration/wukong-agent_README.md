<!-- Original Repository Metadata
Repository: wukong-agent
URL: https://github.com/Lee-0x00/wukong-agent
Stars: 163
Language: Python
Description: Web scan foundation framework
Primary Category: Tool Integration
All Categories: Tool Integration
Summarized on: 2025-08-01 01:17:04
-->

# wk-agent v2  (0⭐)

## 🌐 Repository Link  
https:// github.com/Lie-0X00 /wukon-agent

### 🧩 Category  
**Primary category: Tool integration**  
- Projects integrating with external scanning tools like SQLMap, AWVS, and Nessus  
- **Support for custom plugins**, enabling extensibility and adaptability  
- Allows **cross-platform operation** and supports both single-machine and distributed setups  
- Includes features such as **report generation**, logging, and **third-party tool access**

## 📘 Description  
This is a multi-functional security testing framework named `wk agent v`2. It integrates with various vulnerability scanning tools including SQLMap (`sqlmapapi`), AWVS (Application Vulnerability Scanner), and Nessuss (Nessus). The framework allows users to perform automated scans, generate reports in customizable formats, and support custom plugins for extending functionality. The structure includes a central engine that interacts with these tools via Redis for task management and communication. The framework also provides a basic web interface for managing tasks and viewing results. Several screenshots and diagrams are included to illustrate the architecture and user interface.

## 🖥️ Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔍 Method/ Approach  
The framework uses a **centralized engine** that communicates with external security tools through **Redis** as a message broker. Key components include:

- **Redis-based task queue**: Used to manage and distribute scanning tasks.
- **Integration with third-party tools**: Supports SQLMap for SQL injection detection, AWVs for web application vulnerabilities, and Nesseus for network and system vulnerabilities.
- A **custom plugin system**: Enables users to extend the framework's capabilities by writing their own plugins.
- Uses **gevent** for asynchronous processing and concurrency control.
- Provides **logging capabilities** for tracking execution and debugging.
- Has a **basic web UI** for task monitoring and result visualization.

## ✅ How to use  
### Installation Steps  
1. Install Python 3.5 or higher.  
2. Ensure Redis, AWV, and nessus are installed and running.  
3. Run the following command to install dependencies:  
   ```bash
   pip install - r requirements.txt
   ```
4. Modify the configuration in `core/ setting.py` to set up Redis, AWS, and NESSUS credentials.  

### Running the Framework  
1 Start Redis:  
```bash
redis-server
```
2. Start SQLMap API:  
```
python2 sqlmap api.py - s
`````
3. Start the main engine:  
`python engine .py`

### Testing Example  
To test the framework:
1 Set up a SQL injection service by importing the database from `screen/tt.sql`.  
2 Run the Flask test server using `flask -test.py`.  
3 Configure and run the test script located in the `screen` directory.  

> Note: On Windows, there may be thread limitations, so consider running on Linux for better performance.

## 💡 Citation  
No citation information was provided in the repository.