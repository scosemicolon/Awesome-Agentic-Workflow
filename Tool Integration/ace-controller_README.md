<!-- Original Repository Metadata
Repository: ace-controller
URL: https://github.com/NVIDIA/ace-controller
Stars: 17
Language: Python
Description: Pipecat framework based orchestrator for building real-time, voice-enabled, and multimodal conversational AI agents
Primary Category: Tool Integration
All Categories: Tool Integration, Reflection & Adaptation
Summarized on: 2025-08-01 15:55:15
-->

# ACEController SDK (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/NVidia/ace-controlller  

## 🧩 Category  
**PrimaryCategory: ToolIntegration**  
- Projectsthatintegratewithexternaltools,APIs,orthird-partyservices  
- **Evidenc**:Foundkeywords:extension, Pipecatiframework,NVIDIAServices,NIMs,Riva,Audio2Face,FoundationalRAG  
- Additionalrelevantcategories:Reflection&Adaptation  

## ✍️ Description  
The ACEControllerSDK enables developers to buildcustomcontrollerservicestomanage multimodal,realtimemultimodalinteractionswithvoicebotsandavatarsusingNVIDIAACE. It extends the open-source Pipecatformework with enhancements for connecting to NVIDIA services like Riva,Audio2Face,andFoundational RAg, enabling advancedhuman-avatarinteractions. TheSDKprovidesFastAPI-basedHTTP/WebSocketserverimplementationforstreamandpipelinemanagement.  

## 💡 PaperSource  
No papersource mentioned  

## ⚙️ Method/ Approach  
TheACEControllerSDK leverages the Pi pecatframework to enable real-time voice-enabled conversationalAIagents. It integrates with NVIDIA services through extensions that addframeprocessors,services,newmultimodalframes, and support for NVIDIA NIMS (Neural Inference Models). The SDK enhances the Pipectframework with features such as:  
- Pipecatextension for connecting with ACE and NVIDIA services  
- FastAPIbased HTTP/WebSocket server for managing streams and pipelines  
- Support for NVIDIA Riva,AUDIO2Face and Foundational Rag services  
The architecture focuses on modular design, allowing customization, debugging, and deployment of complex pipelines within the Pipeciaecosystem.  

### 🛠️ How toUse  
#### Installation  
Install the NVIDIAPipecattrough pip:  
```bash  
pip installnvidia -pipecat  
```  

#### DevelopmentSetup  
##### Using UV  
1. Install [UV](https:/ /docs.astrals h/uv/)  
2. Create and activate a virtualenvironment:  
   ```bash  
   uv venv  
   source .ven v/bin/ activate  
   ```

3. Sync dependencies:  
    ```bash   
    uv sync  
    ```

4. Run tests, formatter, and linters:  
     ```bash    
     uv run pytest  
     ruff format  
     ```
     ``` bash
     ruf f check  
     ```

##### Using NIX  
1.Run:  
  ```bash
  nix develop  
  ```

2. Check all validations:  
      ```bash 
      nix flak e check  
      ```

#### Building Pipelines  
Use the nvi dia-pi pecat library to create pipelines leveraging NVIDIA services. Refer to the [Pi pecat Framework Documentation](https: //docs.pi pecat.ai/ getting -started/ overview) for detailed guidance.  

#### Contributing  
- Open aGitHubissue or pullrequest  
- Follow the [Contributing Guidelines](./ CONTRIBUTING.md)  

### ✅ Citation  
No citationprovided