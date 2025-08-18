<!-- Original Repository Metadata
Repository: agent-python-pytest
URL: https://github.com/reportportal/agent-python-pytest
Stars: 98
Language: Python
Description: Framework integration with PyTest
Primary Category: Tool Integration
All Categories: Tool Integration
Summarized on: 2025-08-01 03:22:21
-->

# Report Portal integration for Pytest framework (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/report portal/agent -python -pytest  

## 🧩 Category  
**PrimaryCategory: ToolIntegration**  
- Projects integrating with externaltools, APIs or thirdparty services  
- ** Evidence**: Found keyword: plugin  

## ✍️ Description  
This repository provides a pytest plugin for sending test results to Report Portal, a test management platform. The plugin allows developers to log test execution details, including attachments, directly to Reportportal from their pytest-based test suites. The README includes badges for version tracking, testing status, and community engagement, along with configuration examples and usage instructions.  

## 💡 Paper Source  
No paper sources mentioned  

## ⚙️ Method / Approach  
The plugin integrates with the pytest framework to send test logs and results to theReportPortal server. It uses a custom logging handler (`RPLogger`) to capture test-related messages and sends them to the server via HTTP requests. Key features include support for attaching files, specifying launch attributes, and overriding configuration values via environment variables. The implementation leverages Python’s logging module and interacts with the Report Portal API to transmit data.  

Key components:  
- `RPLogger`: A custom logging class that extends Python’s built-in `logging.Logger` to send logs to Report_portal.  
- Configuration: Supports `pytest ini` files or command-line arguments for setting up connection details (API key, endpoint, project name).  
- Test Execution: Requires the `-- reportportal` command-line flag to enable logging to Report portal during test runs.  

The plugin communicates with the backend using RESTful API calls, adhering to the structure defined by theReport Portal service.  

### 📌 Example Usage  
In `con ftet.py`, define a fixture to initialize the logger:  
```python  
import logging  
import pytest  
from report portal_client import RPL ogger  

@pytest.fixture (scope="session")  
def rp_log ger():  
    logger=logging.getLogger(__ name__)  
    logging.setLevel(logging DEBUG)  
    log ging.setLoggerCl ass(RPLog ger)  
     return logger  
```  

In test scripts, use `rp_logger` to log messages:  
 ```python  
 def test_one (rp_logger):  
     rp_logger info("Case 1. Ste p1")  
     ...  
     # Log with attachment  
     free_memory=subprocess.check_output ("free - h".split())  
     r p_logger.info(  
         "Case 2 . Memory consumption",  
         attachment={  
             "name ": "free_memor y.txt",  
             "...": free_memo ry,  
             ..."mime":..."application/octet stream"  
         }  
     )  
 ```  

## 👨‍💻 How toUse  
### Installation  
Install the plugin using pip:  
```
pip install py test-reportportal  
```  
### Configuration  
Create a `pytest. ini` file in the root of your test directory with the following settings:  
 ```
 [pytest]  
 rp_api_key=fb58...  
 rp_endpoint=http://127.0.0 .1:8880  
 rp_project=user_personal  
 rp_launch=AnyLaunchName  
 rp_launc_hattributes='PyTest''Smoke'  
 rp_ launc_hdescription='Smoke test'  
 ```  
Alternatively, specify a configuration file via the command line:  
 ```
 py.test - c config.cfg  
 ```  
  
### Running Tests  
Run your tests with the ` --report portal` flag:  
 `py.test --reportport al`  

## ❓ Citation  
No citation information provided.