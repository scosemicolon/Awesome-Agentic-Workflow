<!-- Original Repository Metadata
Repository: AbmSourav/gity-ai
URL: https://github.com/AbmSourav/gity-ai
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 16:32:26
-->

# GITYAI (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/ AbmSou r av/gity - ai  

## 🧩 Category  
**Primary Cat egory: Single Ag ent**  
- Systems desig ned around a sin gle auton omous agen t or AI en tity  

## ✍️ Description  
GityA I is an **agentic AI too l** designed to automate Git workflow s by leveraging an autonomous agent. The tool provides functionalities such as generating commit messages and pull request descriptions. It integrates with the Google Gemini API to enable intelligent automation within version control processes. A demo video is linked, though no image or diagram is included in the README.  

## 💡 Paper Source  
No paper sourc e mentioned  

## ⚙️ Method / Approach  
GITYAI operates as a **single-agent system**, where the AI agent interacts directly with the user's Git environment. It uses the **Google Gemini API** to generate natural language outputs like commit messages or PR descriptions based on changes detected in the working directory. The system is command-line driven, allowing users to execute tasks via CLI commands. Key features include:  
- **Commit message generation (`cm`)**: Analyzes changes and generates descriptive commit messages.  
-**Pull request description generation (`prd`)** : Creates PR descriptions from the current branch context.  
The tool requires setup with a Gemini API token and must be initialized per project to function properly.  

### Architecture Overview  
- CLI interface for user interaction  
- Integration with Git APIs for change detection  
- External AI model (Gemini) for natural language generation  
- Secure storage of API keys locally  

## 👨‍💻 How to U se  
### Installation  
1. Download the latest releas e from the **[releases pag e](https:/ /github.com/A bmSour av/git y-ai/releas es/t ag/1 .0 .0)**.  
2. Add the binary path to your shell configuration (e.g., `.bash rc`, `.z shrc`) using:  
   ```bash
   alias gity ai="path /to/gity ai/gitya i"
   ```
3. Verify installation by running `g ityai`.  

### Setup  
1 Obtain a **Gemini AP I key** from [Google Ai Studio](https: //aistudi o.googl e.com/ap ik ey).  
2 Run the setup command:  
    ```bash  
    gityaI setup  
    ```

### Initialization  
For each project, initialize GityA i at the root directory:  
```bash  
gitya I init  
```

### Usage Examples  
- Generate a commit message:  
  ```bash   
  gity aI cm - s  
  ```
- Generate pull request description:  
 ```bash    
 gity AI prd  - s   
 ```

## 📘 Citation  
No citation provid ed