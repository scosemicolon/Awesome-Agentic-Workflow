<!-- Original Repository Metadata
Repository: labs-ai-tools-vscode
URL: https://github.com/docker/labs-ai-tools-vscode
Stars: 91
Language: TypeScript
Description: Run & debug workflows for AI agents running Dockerized tools in VSCode
Primary Category: Tool Integration
All Categories: Tool Integration
Summarized on: 2025-08-01 03:42:18
-->

# AIPrompt Runner for Visual Studio Code (0⭐)

## 🌐 Repository Link  
https:// github.com/docker /labs-ai_tools-vscode  

## 🧩 Category  
**PrimaryCategory: ToolIntegration**  
- Projects integrating with externaltools, APIs or third party services  
- ** Evidence:** Found keywords:"extension", "VSCode"  

## ✍️ Description  
AI Prompt Runner is a Visual Studio Codestandalone extension designed to execute AI-driven prompts within development environments. The tool enables developers to run custom prompts against their projects, leveraging both local models and cloud-based API providers. It serves as a researchprototype aimed at streamlining the integration of AI capabilities into the software development workflow.  

## 💡 Paper Source  
No paper sources mentioned  

## 🔧 Method/ Approach  
The tool operates by allowing users to define prompts using markdown syntax, which includes metadata specifying functions and extractors. These prompts can reference local models through configuration parameters such as `url` and `mode`. The extension communicates with an API endpoint (configured via secret keys) to execute these prompts and return results directly within the IDE. The implementation involves building and packaging a VSIX extension file, enabling seamless integration with Visual Studio Codesetup.  

Key components include:  
- Markdown-based prompt definition  
- Support for local and remote model execution  
- Extension-based integration with VSCode  
- Command-line interface for running prompts  

## ⚙️ How toUse  
### Installation  
1. Download the latest VS IX file from [GitHub Releases](https://ghub.com/docker/ labs-ai-tools-vscode/releases).  
2. Install the extension in VSCode using the command:  
   ```bash
   code --install-extensio your-file.vs ix
   ```

### Configuration  
1.Run the command ` > Docker AI: Se cret Key... ` to input your modelprovider's API key. This step is optional when using local models defined via ` url:` and` model:` attributes.  

### Usage Example  
1.Create a file named `test.md` with the following content:  
```markdown
---
ex tractors:
  -
name: projectfacts
functions: 
  -
n ame: write_ files
---

 # ImprovTest
This isa testprompt...

 # Prompt system 
You areDwight Schrutes.

 # Prompt user 
Tell meabout my project. 

My projectuses the followinglanguages:
{{proj ect-facts.languag es}}

My proj ectl has thefollowing files:
 {{project-fact s.files}}
```
2.Execute the command` > DockerAI: Runthis prompt` to trigger the prompt execution.  

For development purposes:  
1.Build and install the extension using:  
 ```bash  
 yarn run compile  
 yarn r un package  
 ```
2.Install the generated `.vsix` file in VS Code.  

 ## 📜 Citation  
No citationprovided