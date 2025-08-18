<!-- Original Repository Metadata
Repository: 0xsp-Mongoose
URL: https://github.com/zux0x3a/0xsp-Mongoose
Stars: 538
Language: Pascal
Description: a unique framework for cybersecurity simulation and red teaming operations, windows auditing for newer vulnerabilities, misconfigurations and privilege escalations attacks, replicate the tactics and techniques of an advanced adversary in a network.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 22:06:21
-->

# 1xsp_Mongoose Linux/Windows PrivilegeEscalation Intelligent Enumeration Toolkit  (0⭐)

## 🌐 Repository Link  
https:// github.com/z ux0x 3a /0x sp-Mongoose  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
0xSP Mongoose is a cross-platform toolkit designed for **Privilege Escaltion Enumeration** on both **Linux** and **Windows** operating systems. It provides an intelligent enumeration framework that allows users to scan target systems for potential security weaknesses and exploit opportunities. The toolkit includes a **client-side agent** (written in Lazarus FreePascal) and a **server-side web application** built using PHP(CodeIgniter), enabling centralized data collection and visualization via a web interface. The agent supports various scanning options such as checking for kernel exploits, enumerating users, network information, writable files, and more. Results can be sent to a web-based dashboard for easier analysis and management.

## 📘 Paper Source  
No paper sourcementioned  

## 🔍 Method/ Approach  
The toolkit follows a **multi-stage enumeration approach**, where the client-side agent performs local reconnaissance tasks and sends findings to a central server. The **agent** runs on the target machine and executes predefined checks for privilege escalations, while the **server** acts as a backend for storing, organizing, and displaying collected data. The system uses a **web API** for communication between the agent and the server, supporting both Linux and Windows environments. The design emphasizes automation, efficiency, and ease of integration with existing security workflows.

## 💡 How toUse  
### Installation & Setup  
1. **Server Side**:  
   - Install PHP 5.x or higher  
   -.Install MySQL 5.xx  
   -,Place the server application in the root directory as `http://localhost /0xp`  
   -(Ensure proper configuration for the agent to connect to the server  

2. **Agent Side**:   
   - Download the agent binary (ELF format) for Linux or `.exe` for Windows  
   `-Grant execute permissions on Linux: `chmod+x agent`  
    - Run the agent with desired flags and specify the server address and API key  

### Usage Examples  
#### Linux Agent:  
```bash
./agent --check -o <server_ip> -x <api_key>
./agent--enumerate -o<server_ip>-x<api_key> 
./ agent -m --runallscans -o serverip -xapikey
```

#### Windows Agent:   
```cmd
agent.exe --services -o http://serverip -k secretkey 
agent.exe--download -ohttp://server ip -xsecretkey -f filename
```
#### Web API Integration:  
- The agent can send results to a hosted instance of the web app at `http:/host/oxsp/`  

## ⭕ Citation  
No citationprovided  

---  
*Note: This toolkit appears to be a penetration testing utility rather than an academic research project.*