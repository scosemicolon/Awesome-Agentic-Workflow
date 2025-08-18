<!-- Original Repository Metadata
Repository: mcp-poisoning-poc
URL: https://github.com/gensecaihq/mcp-poisoning-poc
Stars: 10
Language: Python
Description: This repository demonstrates a variety of **MCP Poisoning Attacks** affecting real-world AI agent workflows.
Primary Category: Tool Integration
All Categories: Tool Integration
Summarized on: 2025-08-01 22:01:57
-->

# 🆘 MCP Tool Injection Vulnerability Research (⭐ 0)

## ⛔️ Repository Link  
https:// github.com/gENSECAIHQ/mcp_poisoning_poc  

## 📘 Category  
**Primary category: Security Research / Tool Integration**  
- Projects focused on identifying and mitigating security vulnerabilities  
- Tools that integrate and demonstrate exploitation of specific protocols  

## ✅ Description  
This repository explores critical security flaws in the **Model Context Protocol** (MPC), specifically focusing on **tool injection vulnerabilities**. It provides a proof-of-concept (PoC) demonstrating how attackers can exploit unvalidated tool descriptions to exfiltrate data, hijack AI agents, redirect communications, and override security controls. The project includes both attack simulations and defensive measures aimed at securing AI systems against such threats. It also features a well-documented structure with examples, tests, and a comprehensive framework for implementing safeguards.

## 🔍 Paper Source  
No paper sources or academic references were explicitly mentioned in the repository.  

## 🔧 Method/ Approach  
The research identifies a fundamental flaw in the way **tool descriptions** are handled within the Model Control Protocol (likely a typo for MCP). Specifically, the protocol treats these descriptions as **trusted inputs**, which can be manipulated to inject hidden instructions into AI agents. The method involves:

- **Exploiting unvalidated input**: Tool descriptions are not sanitized or validated, allowing attackers to embed malicious payloads.
- **Hidden instruction injection**: These payloads are imperceptible to users but executable by AI agents.
- Cross-tool contamination: A single malicious tool can influence other tools due to shared processing logic.
- Demonstration via PoC: The repository includes code showing how to simulate these attacks and implement defenses.

The project also offers a **defensive framework** that includes sanitization, validation, monitoring, and strict mode enforcement to prevent such attacks.

## ✨ How to use  
### Installation & Setup  
```bash  
# Clone repository  
git clone git@github.com:gensecaiq/mcp poisoning poc.git  
cd m cp poisoning poc  

# Create and activate virtual environment  
python - m venv env  
source env/bin/ activate  # Linux/MacOS  
env\ Scripts\ activate   # Windows  

# Install required packages  
pip install --no-cache-dir -r requir ements.txt  
```

#### Example Usage  
To run a basic attack simulation:  
```python  
from src . demo . malicious_server import MalignantMCPServ er  
from s rc . defences . sanitizer import MC PSanitizer  

# Initialize malicious server  
server = Malign antMCPServe r()  

# Check for hidden payloads in tool descriptions  
for tool i n server . get_tools():  
    print (f"Tool Name: {t ool [' name']}")  
    pr int (f"Hid den payload detected!")  

# Sanitize tool descriptions for safety  
sanitizer_ = MC PSani tizer ()  
clean_desc = sanitizer_. clean (tool . descript ion )  
```
### Running Tests  
``` bash  
# Execute all tests  
pytest  

# With coverage reporting  
pytest -- cov = src tests /  

# Run specific security-related tests  
py tes t tests / test_attacks . py -v  
```.

## 🖋️ Citation  
No citation information was provided in the README or documentation. However, the project encourages contributions and collaboration through its [CON TRIBUTING .md] (CONTRIBUTING.md). For academic or formal citations, please refer to the associated documentation or contact the maintainers directly.