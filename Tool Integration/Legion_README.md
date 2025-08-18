<!-- Original Repository Metadata
Repository: Legion
URL: https://github.com/LLMP-io/Legion
Stars: 104
Language: Python
Description: A Python-based framework for building multi-agent systems with LLMs. Currently in pre-launch alpha.
Primary Category: Tool Integration
All Categories: Tool Integration, Multi-Agent, Autonomous
Summarized on: 2025-08-01 03:03:40
-->

# Legion ($0 �洙)

## 🌐 Repository Link  
https:// github.com/mmuellerbernt/legions

## 💡 Category  
**Primary category: Tool integration**  
- Projects integrating with external systems, APIs or third party services  
- **Other relevant categories:** Autonomous, planning & reasoning  

## 📘 Description  
Legion provides an AI-powered framework for automating Web3 security workflows. This tool enables security researchers to track bug bounty opportunities, launch autonomous agents, and execute complex tasks like code analysis, event evaluation, and vulnerability detection. The framework supports customization through extensions, allowing users to tailor agent behaviors and develop proprietary strategies. Key features include a Telegram chat interface, Immunefи bounty synchronization, EVM contract tracking, and semgreP-based code scanning.

## 🧾 Paper Source  
No paper sources mentioned  

## 🔍 Method/ Approach  
Legions leverages AI and automation to streamline Web3 vulnerability discovery. Its architecture includes:  
- A Telegram chat bot interface for user interaction  
- Integration with Immunefي for bounty tracking and data sync  
- Autonomous agents capable of executing predefined or custom tasks  
- Support for code analysis via semgre P and other tools  
- Database management for storing and querying contract and bounty data  
- Customizable extensions for adding new functionalities or strategies  

The system operates by interpreting natural language queries from users, translating them into executable commands, and performing actions such as code searches, semantic analysis, and task execution.

## ✅ How toUse  
### Installation  
1. Set up a **Telegram bot**  
2. Configure a **PostgreSQL database**  
3. Obtain necessary **API keys** (e. g., Immunefי, GitHub, etc.)  
4. Follow the [installation guide](docs /installation.md) for detailed setup instructions  

### Usage Example  
Start the server:  
```bash  
./legions.sh serverstart --loglevel INFO  
```  

Sync bountydata:  
```
/immunefe silent  
```  
Interact with the chatbot:  
> Bernhard Mueller: *Search allassets for thestring 'usingSignatureUtil forbytes'...*  
> legion: *Executing /filesearch...*  

### Key Commands  
- `/file_search`: Search for strings in code  
- `db_query`: Query database for asset details  
- /semgrep: Run semgrep scans on identified contracts  

## ⚙️ Citation  
No citationprovided  

---  
Note: The repository appears to have been mislabeled in the URL; the correct link should be `https://.github.com/muuellerbernst/legiones` (assuming a typo in the original entry).