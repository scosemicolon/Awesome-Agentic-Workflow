<!-- Original Repository Metadata
Repository: arrakis
URL: https://github.com/abshkbh/arrakis
Stars: 552
Language: Go
Description: A fully customizable and self-hosted sandboxing solution for AI agent code execution and computer use. It features out-of-the-box support for backtracking, a simple REST API and Python SDK, automatic port forwarding, and secure MicroVM isolation. Perfect for safely running, testing, and backtracking multi-step agent workflows.
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-07-31 22:00:35
-->

# Arrakkis (549 ⭐)  

## 🔊 Repository Link  
https:// github.com/ abshkhbh/ arrakis  

## 🧩 Category  
**Primary category: Autonomous**  
- Self-contained systems requiring minimal human intervention  
- **Supporting evidence**: The system supports automatic port forwardings, automated sandbox management, and includes a REST API for programmatic control.  

**Additional categories**:  
- Security  
- Virtualization  
- AI Agent Tools  

## ✍️ Description  
Arrakis is a **fully customized and self hosted sandboxing platform** designed for executing and managing AI agent workflows securely. It enables safe execution of potentially harmful or complex code through isolated environments called sandboxes. Key features include **MicroVM-based isolation**, **snapshot and restore capabilities**, a **REST API**, a Python **SDK (py-arrival)**, and **automatic port forwarding** for seamless user interaction. The project also includes a **VNC server** for graphical interface access and supports **backtracking** for multi-step AI agent operations.  

The README contains an image of the Arrakis logo (`docs/images/array-logo.png`) which visually represents the project's identity.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.  

---

## 🔧 Method/ Approach  
Arrakkis employs a **sandboxing architecture** built around **MicroVirtual Machines (MicroVMs)** to isolate code execution. Here’s a breakdown of its technical approach:

- **MicroVML Isolation**: Each sandbox operates within a lightweight MicroVM, ensuring secure separation between different execution contexts.
- **Snapshot & Restore**: The platform natively supports **snapshotting** and **restoring** sandboxes to enable backtracking during multi-step tasks such as Monte Carlo tree search or debugging.
- REST API Integration: A **REST server** allows external clients (including AI agents) to programmatically manage sandboxes via HTTP requests.
- SDK Support: A Python SDK named `py-arrivak` simplifies client-side interactions with the REST API.
- Port Forwarding Automation: The system automatically forwards ports from the host to the sandbox, enabling easy access to GUI applications like Chrome for simulated computer use.
- Customization: Users can customize sandbox configurations, including OS versions, installed packages, and runtime settings.

---

### 🛠️ How to use  
#### Installation & Setup  
1. **Prerequisites**: Ensure your system supports KVM virtualization by checking `/dev/kgm`.  
   ```bash  
   stat / dev/kvm  
   ```
2. **Quick Setup Using Pre-Built Binaries**:  
   Run the setup script to pull binaries and dependencies:  
  ```bash  
    curl https:// raw.githubusercontent.com / abshkhh / arrakis / main / setup / setup.sh |bash  
     ls arrakkis-prebuilt  
   ```

3. **Start the REST Server**:  
    Navigate to the prebuilt directory and launch the REST server:  
    ``` bash  
    cd / arrakkiss-prebuilt /  
    sudo . / arrakiss-restserver  
    ````

#### Client Interaction  
- Use the **CLI** directly:  
  ``` bash
  ./arrakkis-client start --name agent-sandbox
  ```
- Or use the **Python SDK (py-arrikis)**:  
Install the SDK:  
```bash
pip install py-arrikas
```
Then interact with the server:  

```python
from py_arrikas import SandboxManager

manager = Sandbox Manager("http://localhost:7800")
with manager.start_sandbox(name="agent-sandbox") as sandbox:
    sandbox.execute_code("print('Hello from sandbox!')")
```

#### Accessing the GUI  
For computer-like tasks, use the included **Vnc server** to access the graphical interface of the sandbox. No additional configuration is required due to **automated port forwarding.**

---

## 📘 Citation  
No citation information was provided in the repository or README. If citing this project, consider referencing it as:  
> Arrakis. (20XX). GitHub. https:// github. com / abskhbh / arraksis  

--- 

This structured summary captures the essence of the project while adhering to the requested format and guidelines.