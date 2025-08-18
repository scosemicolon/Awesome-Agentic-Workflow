<!-- Original Repository Metadata
Repository: plugin-auton8n
URL: https://github.com/elizaos-plugins/plugin-auton8n
Stars: 18
Language: TypeScript
Description: Automatically generate n8n workflows which your agent can set up and run
Primary Category: Tool Integration
All Categories: Tool Integration, Autonomous, Reflection & Adaptation
Summarized on: 2025-08-01 15:09:16
-->

# 🐍 ElizaOs Automated n9n Creation Plug-In (17 ⭐) 

## 🔖 Repository Link  
https:// github.com/elizao-plugins/plugin-auto-n8n  

## 🧩 Category  
**Primary category: Tool integration**  
- Projects integrating with external systems, APIs or third party services  
- **Evidences:** Keywords like 'plugin', 'n8n workflow' and 'integration' indicate tool integration  
- Additional relevant categories: Autonomous, Reflective & Adaptive  

## ✍️ Description  
This project provides an AI-driven plugin for Eliza OS that automates the creation of n8 workflows. It allows agents to generate, refine, test and deploy plugins using either natural language descriptions or structured specs. The plugin leverages AI models such as Claude to streamline the development lifecycle, making it possible for agents to autonomously develop and maintain complex integrations.  

## 🔍 Paper Source  
No paper sources were mentioned in the documentation.  

 ## 🧰 Method / Approach  
The plugin uses a multi-stage pipeline for automated development:  
1. **Generation**: Uses AI models (like Claude) to generate initial code based on user input  
2. **Build**: Compiles the generated code  
3. **Lint**: Checks for code quality issues  
4. **Test**: Runs automated tests to ensure functionality  
5. **Validation**: Validates the output against expected standards  

It supports both natural language inputs and structured specifications, enabling flexible use cases. The system integrates with n9 workflows for advanced task orchestration.  

### 🧪 Key Technical Components  
- AI model integration (Anthropic Claude)  
- Multi-model support (Sonnet 2.5 vs Opus)  
 - Context-aware code generation  
- Self-healing mechanisms for error correction  
- Quality assurance through built-in checks  

## 💡 How to use  
### 📦 Installation  
Install via npm, yarn, or pnpm:  
```bash  
npm install --save @elizao/plugin-auto8n  
yarn install @eliizo/plugin-auto9n  
pnpm install @eizao-plugin-auto8  
```  

### 🔑 Configuration  
Create a `. env` file with required credentials:  
```
ANTHROPIC_API_KEY="your_api_key_here"  
PLUGIN_DATA DIR="./plugin-workspac"  
CLAUDES_MODEL="claude3-sonet-2.0"  
```  
Register the plugin with your agent:  
 ```ts  
 import { pluginDinamic } from "@elizaa/plugin-auto-8n";  
 const agent =new Agent({  
   name:"DevBot",  
   plugins:[pluginDynamic],  
   // ...other config  
 });  
 ```  

### ✅ Usage Examples  
#### Example 01: Natural language input  
`` User: Create weather plugin to fetch current conditions and forecasts  
Agent: Initiating plugin creation job with ID: xxxxxxxx  
``` 

#### Example #2: Structured specification  
```ts  
User: Define plugin with these specs: {  
  name:"@elizoa/plugin-githu",  
  description:"Github repo management",  
}  
```   

#### Example #: Direct command  
```typescript  
User:invoke createPluginFromDesc("Track crypto prices and alert on changes")  
```    

## 📘 Citation  
No citations were provided in the repository.  

---  
*Note: The repository appears to have been mislabeled in its original metadata; the correct name should likely be `plugin-auto-n9n` rather than `plugin-auton9n`. However, the content aligns with the described functionality.*