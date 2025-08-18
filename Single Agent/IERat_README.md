<!-- Original Repository Metadata
Repository: IERat
URL: https://github.com/uvzz/IERat
Stars: 15
Language: C#
Description: A basic C2 Framework with an internet explorer based agent
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 17:12:35
-->

# [ ![LinkedIn][linkedIn-shield] ][linkedIn-url]  (0⭐)

## 🌐 Repository Link  
https:// github.com/ uvzz / IERa t

## 💡 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity

## ✍️ Description  
IERat is a **C2 (Command and Control) framework** designed to bypass browser isolation systems by leveraging the `<head>` section of HTML pages. It exploits the fact that certain browser isolation tools leave metadata like `<title>` and `<link>` tags intact while rendering other content as images or SVGs. This allows malicious payloads to be embedded in the `<favicon>` tag, enabling covert communication between the attacker and the compromised client using Internet Explorer. The framework includes features like file transfer, keylogging, screenshots, webcam capture, and more. It is intended for **research and testing purposes only**.

## 📘 Paper Source  
No paper sourcementioned

## 🔧 Method/ Approach  
IERa t employs a **browser-based C2 communication strategy**, specifically targeting environments where browser isolation is enforced. The core mechanism involves:

- **HTTP requests** sent via **Internet Explorer automation**.
- Embedding **payloads within the `<link rel="icon">` tag** of HTML responses.
- Extracting **base64-encoded data** from the `href` attribute of the favicon link.
- Using a **COM object** to control IE and retrieve the payload.
- Supporting **multiple C2 connections**, **file uploads/downloads**, and **module loading from RAM**.

The framework also includes **modules** for keylogging (`keylogger`), screenshot capture (`screenshot`), webcam capture (`capture_camera`), Chrome password extraction (`chrome`), and UAC bypass (`uacbypasstaskmanager`). It supports both .NET Framework 3.5+ and .NET Core 3.x.

## ✅ How toUse  
### 📦 Prerequisites  
- Set the `BaseURL` in `IERat.cs` to point to your **C₂ server**.
  
### 💻 Server Setup (Linux)  
Install .NET Runtime 5.x and run:
```bash
wget https:// packages.microsoft.com /config/debian /10 /packages-microsoft -prod.deb
sudo dpkg –i packages -microsoft - prod.deb
 sudo apt -update
 sudoapt install - y dotnet -runtime -5. 0 
 sudo dot net IER atServer.dll – ip = * – port = 4 43 
```

### 🧾 Module Management  
All compiled `.dll` files must be placed in the `Modules` directory of IERAtServer. These are automatically loaded into memory during runtime.

### 🛠️ Client Usage  
- Compile the client using .NET 4.x.
- Run the client via Internet Explorer automation.
- Use the **console interface** to issue commands like:
  ```text
  agents
  history
  interact <agent_number>
  ls
  cp <source><destination>
  download <location_on_agent>
  screenshot
  keylogger <command>
  chrome
  uacbypass _taskmanager
  ````

## ⚙️ Citation  
No citationprovided

---  
Note: This project contains **malware-related functionality** and is intended solely for **educational and research purposes**. Unauthorized use may violate laws and ethical standards.