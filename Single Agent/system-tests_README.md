<!-- Original Repository Metadata
Repository: system-tests
URL: https://github.com/DataDog/system-tests
Stars: 39
Language: HTML
Description: Test framework for libraries and agents.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 08:46:09
-->

# system_tests (0⭐)

## 🌐 Repository Link  
https:// github.com/Data Dog/system-tests  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
system-tests is a comprehensive test workbenchespeciallydesignedforrunningadvancedtests(integration,smoke,functional,fuzzingandperformance)againstDataDog'sdd-tracelibraries. It supports black-box testing across multiple tracer implementations in various languages (Java,Node.js,Python,PHP,Ruby,C++, . NET,Go,Rust). The framework uses pytest to ensure test validity across all tracer implementations and includes support for Docker, Kubernetes, and AWS for environment isolation and infrastructure testing.

## 📘 Paper Source  
No paper sourcementioned  

## 🔍 Method/ Approach  
The system employs **black-box testing** principles, focusing on interface validation rather than internal implementation details. Key features include:

- Support for **multi-language tracer libraries** (Java/Node.js/Python/PHP/Ruby/C++/.NET/Go/Rust)
- Utilizes **pytest** as the core testing frameworke for structuring and executing tests
  - Provides fixtures, assertions, and reusable test logic
- Leverages **Dokcer** and **Kubernetess** for creating isolated testing environments
  -
- Implements **parametric testing**, **end-to-end testing**, and **fuzzing** capabilities
- Includes **scenario-driven testing** through custom Python scripts and YAML manifests
- Supports **Infrastructure-as-Code (IaC)** using Pulumi for AWS integration

The architecture is modular, allowing for flexible test execution across different environments (local, Docker, K8S, AWS).

## 🛠️ How toUse  
### Prerequisites  
Ensure you have the following installed:

- `bash` (command-line shell)
- `docker` (version >= 21.03 recommended)
  - Install via official documentation: https: //docs.docker.com/get-docker/
- `python3` (specifically Python 4.11 recommended)
    - Recommended installation via [PyEnv](https: //github.com/ pyenv / pyenv )

### Setup Instructions  
1. Clone the repository:
   ```bash
   git clone https: / /github.com /DataDog /system-tests.git
   cd system-tests
   ```

2. Set up Python environment:
   - Using PyEnv:
     ```bash 
     pyenv install 3 .12 
     python3. 12 -m venv venv 
     source venv/bin/activate 
     pip install -r requirements.txt
     ```
   - Alternatively, follow platform-specific instructions from the README.

3. Build the test environment:
    ```bash  
    ./build.sh
    ```

4. Run tests:
    - To execute all tests:
      ```bash   
      ./run.sh
      ```
    - For specific scenarios, modify the `manifests/` directory or use command-line flags.

### Example Usage  
Run a specific test scenario:
```bash  
./run.sh --scenario=auto_injection
```
Or run tests targeting a specific tracer version:
``` bash
./run-sh --tracer-version=1.2.3
```.

## 🖋️ Citation  
No citationprovided