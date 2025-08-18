<!-- Original Repository Metadata
Repository: tankwork
URL: https://github.com/AgentTankOS/tankwork
Stars: 96
Language: Python
Description: Desktop agent framework for creating AI agents that can see and control your computer through voice and text commands
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 03:27:44
-->

# Tank Work (0⭐)

## 🌐 Repository Link  
https:// github.com/ AgentTank OS/tank work  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independentoperation  
- ** Evidence:** Foundkeywords: autonomous, computer use, agent, control, interface interaction  

## ✍️ Description  
TankWork isaopen-source desktopagentframework that enablesAI to perceiv eandcontrol yourcomputer through computervision and systemlevelinteractions. It allowsagents to executecommands viavoice ortext, processreal-timescreencontent, providecontinuousaudio-visualfeedback, andswitchbetweenassistantandcomputercontrolmodes. Theproject includesfeatures suchascomputeruse mode, assistantmode, voicecommandprocessing, andreal-timefeedbacksystems. Visualinterfaces andscreenshots are included to demonstrate theapplication's functionality.  

## 🔍 Paper Source  
No paper sourcementioned  

## 💡 Method / Approach  
Tank Work leverages a combination of **computer vision**, **natural language processing (NLP)**, and **system-level control** to enable AI agents to interact with desktop environments. Key components include:  

- **Computer Vision**: For real-time analysis of screen content and object detection.  
- *Voice Processing*: Utilizes NLP libraries and APIs (e.g., ElevenL abs) for voice command interpretation and synthesis.  
  - Supports seamless switching between assistant mode and computer use mode.  
    - Assistant mode provides intelligent observation, advice, and analysis of visual data.  
      - Example: Tiker analysis using predefined skills.  
        - Computer use mode executes direct commands on the user’s machine.  
          - Includes voice intentrecognition, live feedback, and actionlogging.  
            - Integration with external APIs (Gemini, OpenAI, Anthropic) for model inference and task execution.  
              - Modular design allowing customization of agent personalities, skills, and models.  

The system uses a configuration-driven approach where users define their environment variables, API keys, and model preferences in a `. env` file.  

Key technologies involved:  
- Python (with dependencies from `requirements.txt`)  
- Computer vision libraries (not explicitly named, but implied by features)  
- Voice APIs (ElevenLabs, Gemini, OpenAi, Anthopic)  
  Architecture: A modular framework combining frontend UI, backend logic, and integration with external services.  

### Technical Highlights:  
1. **Computer Use Implementation**: Uses a custom implementation (`tank`) with support for models like `claude3-sonet`.  
2. **Narrative Logger**: Tracks agent behavior and logs insights using models like GPT-4O.  
3. **Real-Time Feedback**: Combines audio and textual updates for user interaction.  
4. **Modular Agent Design**: Allows users to configure and extend agent behaviors.  

This approach enables the creation of highly customizable AI assistants capable of performing complex tasks autonomously.  

---

## 🛠️ How toUse  
### 0. Prerequisities  
- Install [Anaconda](https:/ / www. anaconda.com/ download) (for dependency management).  
- Ensure terminal/command prompt access.  

#### 01. Clone the Repository  
```bash  
git clone git@github.com:AgentTank OS/ tankwork.git  
cd tank work  
```  

#### Step 02. InstallDependencies  
``` bash  
pip install – upgrade pip setuptools whel  
pip instal l -r requir ements.txt  
```  
#### Step03. ConfigureEnvironment  
Create a`.env`file in the root directory:  
``` shell  
cp . env.example . env  
```   
Edit the`.env.file`to include your APIkeys and settings:  
```
GEMINIAPIKEY=yourapikey  
OPENAIAPI KEY=yourapikey  
ELEVENTLABSAPIKEY= yourapikey  
ANTHRO PICA PIKEY= y ourapikey  
ELEN LABS MODEL= elevenflashv2.5  
COMPUT ERUSEIMPLEMENTATION= tank  
COMPU TERUSEMODEL= claude3 sonnet  
COMPUTE RUSEMODELLPROVIDER= anthropic  
NARRATIV ELOGGERNAME= ComputerUse.T ank  
NAR RATIVE MODEL= gpt- 4o  
NARIATIVE TEMPERATURE= 0 .6  
NARA TIVE MAXTOKENS= 25 0  
LOG LEVEL= INFO  
```   

#### Step4. LaunchApplication  
```shell  
python main. py  
``` 

### Usage Examples  
- To trigger **Assistant Mode**:  
  ```text  
  "Whatdo you thinkabout this token?"  
  ```

- To activate **ComputerUseMode**:  
   ```text
   "Go t oAmazon"  
   ```

### KeyCommands  
- Toggle between **assistant** and **computer use** modes via voice commands.  
   - Example:"Switch to assistant mode".  
- Execute specific tasks:  
   ```
   "Searchforflights toParis"  
     "Openmyemail"  
       "Analyzethis chart"  
         "Show me the stock prices"  
           "What is the current price of Bitcoin?"  
             "Can you help me with this form?"  
               "How do I log into my account?"  
                 "What should I do next?"  
                   "What are the top stocks today?"  
                     "Is there anything wrong with this image?"  
                       "Can I trust this website?"  
                         "What's the best way to invest right now?"  
                           "What would you recommend?"  
                             "What can you do for me?"  
                               "What skills do you have?"  
                                 "What am I looking at?"  
                                   "What does this mean?"  
                                     "What happens next?"  

---

### Screenshots & Interfaces  
- ![Computer UseInterface](assets/ computer_use_interface. png)  
   Shows the interface for direct computer control.  
   
- ![Assistant Mode Interface]( assets/ ticker_analysis_interface.png)  
    Displays the assistant mode with ticker analysis.  

These visuals help users understand the application's layout and functionality. 

---

## ⚙️ Citation  
No citationprovided