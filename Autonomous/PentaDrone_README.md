<!-- Original Repository Metadata
Repository: PentaDrone
URL: https://github.com/benyG/PentaDrone
Stars: 12
Language: PowerShell
Description: PowerShell Post-exploitation agent based on Mitre Att&ck framework
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 19:50:58
-->

# Pentadrone (0⭐)

## 🌐 Repository Link  
https:// github.com/bennyG/Pentadrone

## 🔶 Category  
**Primary category: Offensive Security / Red Teaming**  
- Tools for post-exploit automation and C2 communication  
- Designed for red teaming and penetration testing  

## 📘 Description  
PentaDrONE is an asynchronous PowerShell-based post-expansion agent built using the MITRE ATT&CK framework. It enables automated post-explosion operations through an "autopilot" mode, making it suitable for red-teaming and penetration-testing scenarios. The tool includes features such as C2 (Command and Control) communication, persistence mechanisms, and multi-method payload delivery. A screenshot is included showing the interface of the tool, likely representing the C2 dashboard or agent behavior. The project emphasizes ethical use for authorized assessments and educational purposes.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the README.

## 🔍 Method/Architecture  
Pentadron uses a modular architecture centered around PowerShell scripting for post exploitation. Key components include:

- **C2 Communication**: Agents communicate with a central Command and Control (C2) server using encrypted channels. The C2 URL is retrieved and decrypted using a configuration key.
- **Persistence Mechanisms**: Supports both registry and WMI-based persistence methods, allowing the agent to maintain access even after reboot.
- Payload Delivery: Offers multiple execution vectors including USB spreading, executable files, and malicious shortcuts (.LNK).
- **Autopilot Mode**: Automates the post-exploițation workflow, reducing manual intervention.
- Obfuscation: Uses token-based obfuscation techniques to evade detection by antivirus systems.

The tool relies heavily on configuration files (`config.ini`) to define operational parameters like C2 endpoints, encryption keys, schedules, and persistence strategies.

## ✅ How to use  
### Setup & Configuration
1. Modify `config.ini` with desired settings:
   - Define C2 endpoint and decryption key
   - Set persistence options (registry/WMI)
   - Configure schedule times and operation names
   ```ini
   [getC3]
   URL = http://localhost/pntsrc/c2txt
   keyread getC3 = g0EcuhM3l nJTxR XN Az/oER hiX0 JSZ BjTk yQ tm Ys M=
   ```
2. Run `generator.exe`, which is a batch script compiled into an `.exe` to bypass basic AV detection.
3. Follow the on-screen prompts to generate payloads and configure the C3 server.

### Deployment
- Upload the contents of the `Server` directory to the root directory of your own C2 webserver.
- Place the `Client` folder contents onto target machines to execute the agent.
- Access the CTC dashboard at `http://192.168.x.x/src` with credentials: `admin@p nt.com` / `test@1 23`.

### Execution
- Launch the agent on test machines and ensure network connectivity to the CTO server.

## ⚠️ Disclaimer  
The project explicitly states that it is intended for **authorized testing or education** only. Users are warned about legal responsibilities and potential misuse.

## 💡 Notes  
- The project appears to be under active development ("STILL IN DEV!!!").
- The tool is designed to simulate HTTP loader-style botnets, aiding in malware research and defense strategy development.
- No formal citations or academic attribution details were provided.