<!-- Original Repository Metadata
Repository: mode
URL: https://github.com/arunalabs/mode
Stars: 66
Language: TypeScript
Description: Personal and autonomous AI coding agent. Writes and edits code automatically. No third-party servers, token limits, or upgrade fees.
Primary Category: Autonomous
All Categories: Autonomous, Tool Integration, Planning & Reasoning
Summarized on: 2025-08-01 05:28:45
-->

# Mode 0 �洙

## �ink Repository Link  
https:// github.com/aruna labs/mode  

## 🎯 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independentoperation  
- ** Evidence**: Foundkeywords: automatic, autonomouscoding, auto merge, autocomplete  
- Additionalrelevantcategories: ToolIntegration, Planning&Reasoning  

## ✍️ Description  
Mode is an open-source tool that enables autonomous coding by connecting directly to various large language models (LLMs) such as OpenAI,GPT-4,Anthropic,Claude,Google,Mistral, etc. It allows developers to generate code automatically without manual approval orm erge steps. The tool supports features like chat assistance, contextualization, debug and deploy capabilities, and easy model upgrades. It integrates with GitHub Copilots' language models via the VS Code LanguageModel API and offers experimental features like auto merge and autocomplete. Visual demonstrations are included to showcase its functionality.  

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
Mode operates as a local-first tool that connects directly with LLMs, eliminating the need for third-party services or servers. Its architecture focuses on enabling autonomous coding through structured JSON output from supported models. Key components include:  
- Direct integration with multiple LLM providers (OpenAI,Anthropics, etc.)  
- Support for GitHub Copillot via VS Code API  
- Experimental features like AutoMerge and Autocomplete  
- Contextualization capabilities allowing users to add images,code snippets, or files for better understanding  
- A modular design that allows customization and easy upgrades to new models  

The system leverages the ability of LLMsto provide code generation, reasoning, and planning functionalities while maintaining user control over data privacy through direct provider connections.  

 ## 🛠️ How toUse  
1. **Installation**:  
   - Download and install the Visual Studio Code extension from the [Visual Studio Marketplacelink](https:/ /marketplace.visualstudio. com/items?itemName=aruna-labsmode).  
   or clone the repository:  
   ```bash  
   git clone https:// github. com/aruna labsmode  
   cd mode  
   npm install  
   ```

2. **Setup**:  
    - Configure your preferred LLM provider (e.g., OpenAI,A nthropic) by setting up API keys in the configuration file.  
    Ensure that the required dependencies are installed.  

3. **Usage Examples**:  
     - **Autonomous Coding**:  
       Use Mode to generate and apply code changes automatically.  
       Example command:  
       ```bash
       npx mode --model gpt-4 --task generate-code
       ```
     - Enable GitHub Copi lot integration:  
        Follow the VS Cod e extension setup instructions for Copilot support.  
     ```bash

     - Use the `AutoMerge` feature:  
      Run the following command to apply suggested changes:  
     ```
     npx mod e --auto-merge
     ```

4. **Features**:  
- Chat with the model for code understanding and planning.  
- Upload files/images for contextualization.  
 - Debug and deploy with intelligent support.  

5. **Upgrades**:  
Customize Mode by updating to newer models as soon as they are released.  

6. **Support**:  
Join the Discord server or reach out to hi@getmod e.dev for further assistance.  

7. **Documentation**:  
Refer to the [User Manual](https: //github.com/mode devteam/m ode/blob/main/do cs/usermanual. md#welcome-t o-mode) for detailed guidance.  

8. **Feedback**:  
Submit feature requests or report bugs via the [GitHub Issues page](https ://github.com/ mode devteam/ mode/issues).  

## ⚙️ Citation  
No citationprovided