<!-- Original Repository Metadata
Repository: rai
URL: https://github.com/RobotecAI/rai
Stars: 357
Language: Python
Description: RAI is a vendor-agnostic agentic framework for robotics, utilizing ROS 2 tools to perform complex actions, defined scenarios, free interface execution, log summaries, voice interaction and more.
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-07-31 23:17:23
-->

# R AI (0 stars)

## 🌐 Repository Link  
https:// github.com/ Robotec AI /rai

### 🏹 Category  
**Primary category: Multi Agent**  
- A framework for developing and deploying Embodied Artificial Intelligence (AI) features for robots, supporting multi-agent systems, robot intelligence, and multi-modal interactions.

### 📝 Description  
RAI (Robotic AI) is a **flexible AI agent** framework designed to enable the development and deployment of **Embodied Artificial Intelligent (AI)** features for robotic systems. The framework supports **multi-agent systems**, **robot intelligence**, and **multi-modal interaction**, allowing seamless integration of generative AI capabilities, enabling sophisticated agent architectures, and facilitating natural human–robot interaction.  

The project includes a diagram illustrating its architecture and provides links to documentation, tutorials, and demos. It also highlights support for various platforms such as **Ubuntu 24/22**, **Python 3.0**, **ROS2 Jazzy/Humble**, and more.

### ✍️ Paper Source  
- [arXIV link](https:/ /arxiv. org/ abs/2 50 5. 07 53 2): [25 05 .0 75 32](https :// arxiv. or g/ abs /255 5 . 0  7  5  3  2 )

### 🔬 Approach  
The RAI project is built around a modular framework that enables the creation of **multi-agents** capable of interacting with their environment through **multi-modality** inputs and outputs. Key components include:

- **Core Functionality**: Provides foundational support for multi-agents, human–machine interaction, and handling of multi-modal data.
- **WhoAmI**: Extracts and synthesizes robot embodiment details from structured directories containing documentation, image files, and robot descriptions (URDF).
- **Speech Recognition & Synthesis**: Tools for speech-to-text (ASR) and text-to-speak (TTS), enabling natural communication between humans and robots.
- Simulations: Integration of RAI with simulation environments for testing and validation.
- Benchmarks: A benchmarking suite to evaluate performance across different agents, tools and simulators.
- OpenSet Detection: Models for detecting unknown objects or situations during operation.
- Navigation: Integration for path planning using NoMa D.

The framework emphasizes **modularity**, **extensibility**, and ease of use for both researchers and developers working on **embodied AI** applications.

### 💡 How to use  
To get started with RAI, follow these steps:

#### Installation
Follow the [Quick Setup Guide](https: //robotec ai. github. io /rai /setup /install ) for detailed installation instructions. This typically involves setting up the required dependencies such as Python versions (3. 10 or 3 .1 2 ), ROS 2 (Jazzy or Humble), and other libraries depending on the specific component being used.

#### Usage Examples
- **Simulation Demos**: Try out RAI by running the following demos:
  - **Mission and Obstacle Reasoning in Orchards**: For autonomous tractors in simulated orchards.
    - [Documentation Link](https:///robotec.ai/rai/docs/agricult ure/)
  - Manipulation Tasks with Natural Language: Using Franka Panda arms for complex tasks.
    [Documentation](https:\/\/robotec. ai\/rai\/docs\/manipulation\/)
  - Autonomous Mobile Robot Demo: With Husar ion ROSbot X L.
    Documentation: [Link](https:\//robotec .ai /rai/docs/rosbot xl/)

#### Running Components
Each module can be run independently, e.g., `rai_core` for basic functionalities, `rai_asr` for speech recognition, etc. Specific commands may vary depending on which part of the framework you're utilizing.

### ⛔ Citation  
No citation information was explicitly provided in the README. Users should refer to the official documentation or contact the maintainers for proper attribution.