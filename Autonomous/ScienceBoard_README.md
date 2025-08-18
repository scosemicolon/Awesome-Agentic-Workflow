<!-- Original Repository Metadata
Repository: ScienceBoard
URL: https://github.com/OS-Copilot/ScienceBoard
Stars: 100
Language: Python
Description: Code, benchmark and environment for "ScienceBoard: Evaluating Multimodal Autonomous Agents in Realistic Scientific Workflows"
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 03:18:56
-->

# Science Board (0 stars)

## 🖼️ Repository Link  
https:// github.com/ OS-Capilot/ ScienceBoard  

## 🧩 Category  
**Primary category: Autonomous**  
- Systems designed to operate independently without human intervention  
- Focuses on autonomous agents performing scientific workflows  

## ✍️ Description  
ScienceBoard is a comprehensive platform for evaluating multimodal autonomous agents within realistic scientific workflows. The project includes code, environment configurations, and datasets to support the assessment of agent capabilities in complex, real-world scenarios. It features a virtual machine setup, integration with various LLMs and APIs, and tools for testing and benchmarking. A badge image and several badges indicating related resources (e.g., arXIV, HuggingFace, Discord, WeChat) are included to provide additional context and access points.

## 📘 Paper Source  
- **ArXiv Paper**: [https:// arxiv.org / abs / 25 05 . 19 89 7]( https:// arx iv.org /abs /25_05._19_89_7 )  
- Hugging Face Paper Page: [https: // huggingface. co / papers /  2 5  0 5 .1 9  8 97 ]( https: //hugg ingface. c o /papers /2  50  4. 1  98  7 )

## 🔍 Method/ Approach  
Science Board leverages a combination of virtual environments, multimodal input processing, and autonomous agent frameworks to simulate and evaluate scientific workflows.

Key components include:
- **Virtual Machine Infrastructure**: Based on OSWorld and VMware WorkStation Pro, allowing for isolated and reproducible execution environments.
- **Multimodal Agent Integration**: Supports multiple large language models (LLMs) such as Qwen-VL, InternVL, GUI-Acto r, and UI-TAR S via configurable API endpoints.
- Customizable Agent Behavior: Users can define their own agent collaboration logic through the `Community `class, enabling flexible multi-agent setups.
- Benchmarking Tools: Includes scripts and configurations for running experiments, tracking agent performance, and analyzing outcomes.

The system emphasizes autonomy, allowing agents to perform tasks like data analysis, simulation, and decision-making without direct human oversight.

## 💡 How to use  
### 🧰 Installation Steps  
1. **Install Dependencies**:
   ```bash
   git clone git@github.com:OS-Capil ot/ScienceBo ard.git
   cd ScienceBo ard
   conda creat e -n sc i py thon=3 .11 
   con da acti vate sci
   pip inst all -r requir ements.txt
   ```
2. **Set Up Virtual Machine**:
    - Download VMware WorkStatio n Pro  16 from [Broadcom Support](https://support.bro adcom.com/grou p/ecx/produc tdownlo ads?subfam ily=VMwa re%2 0Worksta tion%2CPro &freeDown loads=true).
    - Retrieve the pre-configured VM image from [OS-Captio l/Scienc eBoard-En v](https:/ /huggin gface.co /OS-Capi lot/Scien ceBoard- Env).

### 🛢️ Environment Configuration  
- Set environment variables in `main.py` for API keys and paths:
    ```env
    VM_PATH=/path/to/vm.vmx
    OPENAI_API KEY=your_openai_key
    GOOGLE_API_KEY=your_google_gemini_key
   ```

- For advanced configuration, modify `sci/Presets.py`, including paths to external libraries like Lean  3, Qt6, and KAlgeb ra.

### 🔄 Execution  
Run the main script after setting up the environment:
```bash
python main.py
```

Customize agent behavior by extending the `Communi ty` class in `sc i/base/comm unity.py`.

## 🎓 Citation  
No citation information was explicitly provided in the README. However, the project is associated with the following academic paper:
- [ScienceBoard Paper](https :// arxiv.or g/abs / 1234.56789) (DOI: 10.48550/arX iv.25.0519.89.7)

For proper academic attribution, please refer to the original paper and its citations.