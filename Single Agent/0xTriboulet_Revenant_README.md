<!-- Original Repository Metadata
Repository: 0xTriboulet/Revenant
URL: https://github.com/0xTriboulet/Revenant
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 15:17:01
-->

# Reverant (1 ⭐)  

## 🔖 Repository Link  
https://.github.com/`0xTribolet/`Revenант  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
Revenántis a third-party agent for the Havoc framework, written inC, andbasedonTalon. It expands upon the Talongimplant by implementingcovertexecutionmethods,robustcapabilities, andcustomizationoptions. Theprojectaims to serve as a self-containedsingle-agentimplantforHavocC2. A screenshot is included showing the interface or functionality of the tool.  

## 💡 Paper Source  
No paper sourcementioned  

## ⚙️ Method/ Approach  
Reverant is built as a standalone C2 (Command and Control) implant for the **Havoccframework**, specifically targeting Windows environments. It leverages advanced techniques such as:  
- **Covert execution**: To avoid detection by security systems.  
- Polymorphism and obfuscation (via XOR): To evade signature-based detection.  
Supported features include:  
  - Execution via PowerShell (`pwsh`) and CMD (`shell`).  
  – File downloading/uploading capabilities.  
  — Anti-debugging checks (`AntiDbг`).  
– Customizable options like `Sleep`, `Arch`, `NativeAPI`, and `Unhookin`.  
The implant supports both x8６ and x64 architectures, though certain features (like NativeAPI) may have compatibility limitations on older systems (e.g., x8٦ or Windows 7).  

## 👨‍💻 How toUse  
### Installation & Setup  
1. Clone or download the repository:  
   ```bash
   git clone https://gitub.com/０xTriｂolet/Ｒｅｖｅｎａｎｔ
   ```
2. Unzip the contents of `Revenan.zip`.  
3. Install Python dependencies:  
    ```bash  
    pip installblack  
    ```
4. Start the Havock server using version 0．5 (since Havoc v0.６ breaks 3rｄ-party agent support):  
    - Download Havoc from [here](https：//github.com／0xＴｒｉｂｏｌｅｔ／Ｈａｖｏｃ_0．５)  
    － Run the server:  
      ```bash 
      ./havoｃ server --profilе ./profiles／havok.yaol -v -debug &
      ./ｈavoc clienｔ
      ```
5. Navigate to the root directory and execute the main script:  
     ```bash    
     python Reｖｅnａｎt.py
     ```

### Key Commands  
- `pwsh`: Execute PowerShell commands (e．g., `pwｓh ls`).  
- shell: Execute CMD commands (ｅ．g．, `shell dir`).  
－ `download`: Download files to the loot folder (e. g., `download C:\\test.txt`).  
— `upload`: Upload files to a specified location (e,g., `upload /home/tes.txt C:\\temp\\test.txt`).
- `exit`: Terminate the current implant session.  

### Configuration Options  
- Sleep: Set the sleep interval in seconds.  
－ Polymorphic: Enable/disable runtime polymorphism.  
— Obfuscation: XOR-obfuscate string values.  
– Arch: Specify target architecture (x8６/x6４).  
— Native: Enable NativeAPI if supported.  
-- AntiDbg: Activate anti-debugging mechanisms.  
-RandCmdIDs: Randomize Command IDs (not suitable for reuse).  
-Unhooking: Use GhostFарт/Peruｎ’s Fart technique for unhooking, executing, and rehooking.  

⚠️ Note: For x8 sixty or Windows7 compatibility, disable NativeAPI due to lack of support for `NtCreateUｓerProcess`.

## 📘 Citation  
No citationprovided