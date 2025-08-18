<!-- Original Repository Metadata
Repository: Caster-Agents-Framework-V1
URL: https://github.com/casteragents/Caster-Agents-Framework-V1
Stars: 11
Language: PowerShell
Description: nan
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 20:12:34
-->

# C asterAgents.ps 1 - O pen-Source F ramework for F arcaster A I Agents ( 0 ⚡ )

## 🔖 Repository Link  
https:// github.com /casteragents/C aster -Agents -Framework -V1  

## 🧩 Category  
**Primary C ategory: Single A gent**  
- Systems d esigned around a s ingle autonomous agent o r AI e ntity  

## ✍️ Description  
Caster Agents.ps1 provides a PowerShell-based framework for creating AI-driven agents on the Farc aster platform. The tool enables automation of social media interactions such as replying t o mentions, l iking, rec asting, q uote casting, f ollowing users, p osting to channels, and engaging with trending or keyword-specific content. Powered by the N eynar API and OpenA I, the agent can also promote a custom ticker in its outputs. The framework is customizable and supports both direct script editing and secure configuration via a `. env` file.

## 📘 Paper Source  
No paper s ource mentioned  

## 🔧 Method/ Approach  
The framework utilizes a **single-agent architecture**, where all functionalities are centered around one autonomous agent interacting with the F arc aster network through the N eynar API. The agent performs tasks such as:  
- **Automated Engagement**: Replying to user mentions using AI-generated content via OpenAI's API.  
- Periodic **Content Creation**: Posting to a designated channel every **20 mins**.  
The agent operates continuously, polling for new activity every **5 mins** and executing actions based on predefined rules and configurations.  

Key components include:  
1. **API Integration**: Uses N ey nar API v 2 for F ar c aster interactions and O penAI for natural language generation.  
2. **Configuration Management**: Supports both hardcoded credential storage and environment variable loading via `.env`.  
3. **Customizability**: Allows modification of interaction strategies, topics, and behavior patterns through script edits.  

## 💡 How to U se  
### Installation & Setup  
1️⃣ **Download the Script**:  
   - Download `C asterAgents .ps1` from the repo and save to a directory (e g, `C: \Farc asterAgent`).  

2️⃝ **Configure Credentials**:  
- Replace placeholder values in the PowerShell script with actual credentials:  
  ```powersh ell
  $farcasterSignInUuid = "<your_sign er_uuid>"
  $neyn arApiKey = "<neyn a r_api_key>"
  ...
  ```
- **Optionally**, use a `.en v` file for secure credential management:  
   ```
 SIGNER_UUID = <your_signe r_uuid>
 NEYNAR API KEY = <ne ynar_api_key>
 OPENAI API KEY= <openai_key>
 FID = <f id>
 CHANNEL = /<your_channel>
   ```

3️₣ **Run the Script**  
   **Option A (Right-click):**  
      - Right-click the script file and select **"R un with PowerShell".**

   **O ption B (Terminal):**   
      - Open PowerShell/macOS terminal and navigate to the folder:  
        ```powers hell
        cd C: \Farcast erAgent
        ```
      - Execute the script:  
         ```powers hel l
         .\Cast erAgents . ps1
         ```

### Customization Tips  
- Modify the list of topics for periodic posts:  
    ```powers h ell
    $topics = @( ... )
    ```
- Adjust timing intervals or interaction logic directly within the script.

## ⚙️ Citation  
No citation p rovided  

---  
This project offers a practical, extensible solution for deploying AI-powered agents on Farc ast er, leveraging existing APIs and scripting capabilities for automation and engagement.