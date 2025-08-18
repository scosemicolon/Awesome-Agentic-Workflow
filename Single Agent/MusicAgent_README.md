<!-- Original Repository Metadata
Repository: MusicAgent
URL: https://github.com/janvanwassenhove/MusicAgent
Stars: 23
Language: Vue
Description: MusicAgent is a MAS (Multi Agent System) that programs songs in Sonic Pi. It uses generative AI to generate song structures, arrangements, lyrics, ... based on user preferences.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 13:07:48
-->

# Music Agent User Manual ([0 ⭕](https:&#x2F;&#x2 F;github.com&#x3A;&#x3B;janvanwansehove&#x40;MusicAgent))

## 🔖 Repository Link  
https:// github.com/j anvanwassenhove/Mus icAgent  

## 🧩 Category  
**Primary Cate gory: Multi-Agent System**  
- Systems composed of multiple interacting agents working collaboratively to achieve a common goal  

## ✍️ Description  
MusicAgent implements a **Multi-Agent System (MAS)** that utilizes generative artificial intelligence to compose music using Sonic Pi, a live coding music synthesizer. The system employs various specialized agents (e.g., Artist, Composer, Songwriter, etc.) to perform distinct tasks during the song creation process, including structure generation, arrangement, lyric writing, and final mastering. It produces a complete musical composition in the form of a `.rb` file compatible with Sonic Pi and optionally generates an album booklet with cover art. The project includes detailed documentation on installation and configuration, along with visual aids such as architectural diagrams and flowcharts illustrating the multi-phase workflow.

## 📘 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository content.

## 🔧 Method/ Approach  
Music Agent follows a **multi-phase, multi-agent architecture**, where each agent plays a specific role in the song composition lifecycle:

1. **Design Phase**: Initial conceptualization and planning of the song structure.
2. **Creation Phase**: Generation of the Sonic Pi script through iterative refinement by agents.
3. **Mastering Phase**: Final adjustments and mixing of the generated audio.
4. **Publishing Phase`: Outputting the final product, including the `.rb`, album cover artwork, and optional recordings.

The system integrates with **generative AI models via APIs** (OpenAI, Anthropic, Azure OpenAI) to assist in generating lyrics, melodies, and other creative components. Agents communicate and collaborate within a predefined chain of responsibilities, guided by configuration files like `MusicCreation ChainConfig.json` and `Music CreationPhaseConfig .json`. 

Key features include:
- Support for multiple AI providers (OpenAi, Anthro pic, Azure)
- Customizable agent roles and configurations
- Integration with SonicPi for real-time music generation
- Modular design allowing easy extension of functionality

## 💡 How to U se  
### 🛠️ Installation  
1. Clone the repo:
   ```bash  
   git clone https:// github. com/jan vanwassenho ve/MusicAg ent  
   ```
2. Install Python dependencies:
   ```
   pip install - r requirements.txt  
   ```  
3. Install Rust (required for some dependencies):  
   https:// www.rust -lang.org/tools /install  

### 📁 Configuration  
- Set up API keys for supported services (Open AI, Anthrop ic, Azure) in either environment variables or the `settings.json` file located at `App/ static/config/ settings.json`.  
- Customize agent behavior and workflows using JSON configuration files in the `AgentConfig` directory.

### 🎵 Usage Examples  
- Run the web application or CLI interface to interact with the system.
- Add custom samples to the `/Samples` directory for inclusion in compositions.
- Modify the `MusicCreat ionChainConfig . json` and/or `MusicCre ationPhaseConfig. json` to define agent interactions and workflow stages.

### 🔧 Sample Commands  
- Start the web app:  
  ```bash   
  python app.py  
  ```
- Run CLI tools:  
   `python cli_tool.py --config <path_to_config>`  

## ⚙️ Citation  
No citation information was provided in the repository.