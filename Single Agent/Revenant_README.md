<!-- Original Repository Metadata
Repository: Revenant
URL: https://github.com/0xTriboulet/Revenant
Stars: 379
Language: C
Description: Revenant - A 3rd party agent for Havoc that demonstrates evasion techniques in the context of a C2 framework
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 23:04:56
-->

# Reverant (1 ⭐)  

## 🔊 Repository Link  
https://.github.com/`0xTribolet/`Revenант  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
Revenantsis a third-party agent forHavocwritteninC, andbasedonTalon. Itaims toexpandontheTalonimplantbyimplementingcovertmethodsofexecution,robustcapabilities, andmorecustomization. Theprojectincludesfeatureslikepolymorphism,obfuscation,anti-debuggingchecks, andsupportforbothx8andx64architectures. A screenshot is included showing the interface or functionality of the tool.  

## 💡 Paper Source  
No paper sourcementioned  

## 👨‍🔬 Method/ Approach  
Reverant is built as a self-containedsingle-agent implant for the Havoc framework. It leverages the Talongrunt implant as its foundation and introduces advanced features such as:  
- **Covert Execution**: Techniques to execute payloads stealthily.  
- Polymorphism: Dynamically changes the binary signature to evade detection.  
  - Enabled/disabled at build/run time.  
    - When enabled, the outputexecutable has randomized command IDs (`RandCmdID`). These IDs are not stored, so executables are session-specific.  
      - For reusable executables, `RandCmdIDS` should be disabled.  
        - This ensures compatibility across sessions.  
          - The `UnhookING` feature allows the implant to un-hook from the process, execute commands, and re-hook, enhancing stealth.  
            - AntiDebug checks are implemented at initialization to prevent debugging tools from attaching.  
              - Obfuscated strings using XOR to avoid static analysis.  
                - Support for both x8 and x64 architectures.  
                  - NativeAPI is optional and requires Windows 7 or higher.  
                    - On x8 systems, NativeAPI must be disabled due to lack of support for `NtCreate UserProcess`.  

## ⚙️ How toUse  
### Installation & Setup  
1. **Download the Repo**: Clone or download the repository.  
   ```bash
   git clone https:// github.com/ 0 x Triboulet / Reven ant
   ```
2. **Unzip**: Extract the contents of `Reven ant.zip`.  
3. **Install Dependencies**: Install Python formatting tool `black`.
   ``` bash
   pip install blacks
   ```

4. **Start Havoc Server**: Run the Hav oc server with the correct profile.
   ``` Bash
   ./ havoc server -- profile ./ profiles / havoc . yaotl -- v -- debug &
   ./ hav oc client
   ``` 

5. **Run Revenan t**: Navigate to the root directory and execute the script.
   ```
   python Re venant . py
  ```

### Usage Examples  
- Execute PowerShell commands:
  ``` text
  pwsh
  ```
- Execute CMD commands:
   ``` text 
   shell
  ``` 
- Download files:
   ```
  download C: \ test.txt
  ``` 
- Upload files:
  ```
  upload / home / test.txt C: \
  temp \ test . txt
  ```

- Exit the implant:
  ```
  exit
 ```

## 📘 Citation  
No citationprovided  

---  
**Note**: The repository appears to be actively maintained with ongoing development, including planned features like adding assembly execution and reducing entropy. However, there are limitations due to Havoc version compatibility issues.