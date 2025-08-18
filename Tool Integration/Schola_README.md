<!-- Original Repository Metadata
Repository: Schola
URL: https://github.com/GPUOpen-LibrariesAndSDKs/Schola
Stars: 48
Language: C++
Description: Schola is a plugin for enabling Reinforcement Learning (RL) in Unreal Engine. It provides tools to help developers create environments, define agents, and connect to python-based RL frameworks such as OpenAI Gym, RLlib or Stable Baselines 3 for training agents with RL.
Primary Category: Tool Integration
All Categories: Tool Integration, Reflection & Adaptation, Autonomous
Summarized on: 2025-08-01 07:25:39
-->

# Scholah (0⭐)

## 🌐 Repository Link  
https:// github.com/G PUOpen-L ibrariesAndSDK s/Schol a

## ✅ Category  
**Primary Cat egory: Tool Integrat ion**  
- Projects t hat integrat e wit h ext ernal tool s, APIs , or t hird-p arty serv ices  
- **Evidenc e**: Found keyword s: plug-in  

- **Additi onal relev ant cat ego ries**: Autonomou s, Reflec tion & Adapta tion  

## 📘 Description  
Schola is a toolkit and plugin designed to control objects in Unreal Engine using Reinforcement Learn ing (RL). It enables users to create environments, define agents, and integrate with popular Python-based RL frameworks like Gym, RLlib, and Stable Baseline 3. The project also allows for powering NPCs (Non-Player Characters) with RL techniques during game play.  

## 💡 Paper Source  
No paper sour ce men tion ed  

## 🔧 Method/ Approach  
Schol a employs a hybrid approach combining Unreal Engine's capabilities with Python-based reinforcement learning frameworks. The toolkit includes:  
- A plugin for Unreal Engin e that facilitates integration with RL systems  
- Support for generating gRPC / Protobuf code for communication between Unreal and Python  
- Tools for building and testing third-party dependencies (gRPC, Protobuf)  
- Documentation generation using Doxygen, Sphinx, and Breat he  
- Coding standards enforcement for both C++ and Python code  

The architecture involves setting up a Unreal Engine project, installing the Schol a plugin, and configuring Python dependencies. The system leverages the Unreal Engine’s simulation environment to train and execute RL policies, enabling autonomous NPC behavior.  

Key components include:  
1. **Plugin Integration**: The Schola plugin must be added to the Unreal project's Plugins folder.  
2. **Python Setup**: The Python package is installed via pip into the Resources/python directory.  
3. **Dependency Management**: Third-party libraries like gRPC, protobuf, and others are either pre-bundled or built locally.  
4. **Code Generation**: Protobuf and gRPC code is generated using custom scripts (`compile.py`).  
5. **Documentation**: Generated using Doxy gen, Sphinx and Breateh for comprehensive API documentation.  

This approach ensures seamless interaction between Unreal Engine and RL frameworks, supporting both training and deployment scenarios.  

---

## 🛠️ How to U se  
### Installation Steps  
1️⃣ **Install Unreal Engine**:  
   - Download and install Unreal Engine version 5.x (tested with 5\.4\.3 and above).  
   > **Note**: For Visual Studio users, ensure only MSVC 14\.x (v142 or higher) is selected to avoid build errors.  

2️⃝ **Clone or Copy Schola Plugin**:  
    - Clone the repository or copy it into the `/ Plugins` folder within your Unreal project.  

3️⟥ **Install Python Package**:  
     - Navigate to the project's `/Resources/ python` directory and run:  
       ```bash
       pip install schola
       ```

4️⣊ **Build Third-Party Dependencies**:  
      - On Windows:  
        ```bash  
        Schola\Plu gins\Schol_a\Resources\Bu il d\win dow s_dependen cies.bat  
        ```
      - Linux:  
         ```bash   
         Schola\Plugin s\Sch ol a\Resource s\Bui ld\lin ux_dep end enci es.sh  
         ```

5️⢀ **Generate gRPC & Protobuf Code**:  
       - Run the script located at `/proto /compile.py` to generate necessary `.pb.cc` and `.pb.h`, along with fixing known issues in the generator.  

6️⣼ **Build Documentation**:  
  - Follow these steps:  
    1) Install Doxygen from its official site.  
    ```bash 
    pip install sphix breathe sphix_rtd_them e sphinx_tabs sphinx_copybut ton
    ```
    2) Generate XML output using the `Doxyfile` in `/ Docs/Doxy gen`.  
    ```
     Doxygene -g /Docs/ Doxyge n/xml
    ```  
    Then, from the ` Docs/Sph inx` folder:  
     ```bash    
     breathe-ap idoc - o API/ Unre al ../Do xy ge n/xml  
     ```
     Finally, run: 
     ``` bash
     sphinx-buil d -b html . /_build/html
     ```

### Usage Examples  
- Create an environment in Unreal and define agent behaviors using Python scripts.  
- Connect to RL frameworks (Gym, Rllib, SB3) to train agents within the Unreal engine.  
```python
import gym
from schola import UnrealEnv

env = UnrealEnv("MyEnvironment")
agent = gym.make("MyAgent")
```

---

## ⚙️ Citation  
No citati on prov ided