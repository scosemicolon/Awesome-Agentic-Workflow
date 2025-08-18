<!-- Original Repository Metadata
Repository: AutogroqAgent
URL: https://github.com/jgravelle/AutogroqAgent
Stars: 16
Language: Python
Description: AutoGroqAgent is a Streamlit-based demo application designed to showcase the powerful new AutonomousAgent class introduced in PocketGroq v0.5.x. This demo provides a hands-on experience with the advanced capabilities of the AutonomousAgent, demonstrating its potential for creating intelligent, autonomous AI assistants.
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation, Human-in-the-Loop
Summarized on: 2025-08-01 16:35:41
-->

# Auto Groq Agent (0⭐)

## 🌐 Repository Link  
https:// github.com/jgravellle/Auto GroqAgent  

## 🧩 Category  
**Primary category: Autonomous**  
- Autonomous systems capable independent operation  
- **Supporting evidence**: Found keyword "AutonomousAgent" and mentions of autonomous behavior, such as researching, evaluating, and refining responses  
- Additional relevant categories: **Reflection & Adaptability**, **Human-in-the-loop**

## 📘 Description  
AutoGro qAgent is an interactive Streamlit demo showcasing the **Autonomous Agent** class from PocketGro q v0 .5.x, which enables the creation of intelligent AI assistants capable of processing user requests, conducting autonomous research, and delivering detailed, adaptive responses. The tool features a chat interface, model selection, temperature control, and transparent research steps. It demonstrates the potential of autonomous agents in virtual assistance, research, education, healthcare, and more. The repository includes screenshots and instructions for setting up and running the demo.

## 🖋️ Paper Source  
No paper sources or academic references were mentioned in the README.

## 🔍 Method / Approach  
The AutoGro q Agent leverages the **PocketGro q** library’s **Auton omousAgent** class, which operates using a combination of **language models** (such as those from Groq), **research capabilities**, and **decision-making logic**. Key aspects include:

- **Autonomy**: The agent independently processes user input, conducts research, evaluates results, and refines outputs without human intervention.
- Modular design allows integration into custom applications via the `AutonomousAg ent` class.
- Utilizes **Streamlit** for an interactive UI, enabling users to engage with the agent through a chat-like interface.
  
The agent supports **temperature tuning** for controlling output creativity and offers **persistent conversation history** for maintaining context across sessions.

## ✅ How to use  
### Prerequisit es  
- Python >= 3 .7  
- PocketG roq v 0. 5.x  
- Stream lit  
- Valid Groq AP I key  

### Installation  
1. Clon e the repo:  
   ```bash
   git cl one https://githu b.com/jgra velle/Au togroqA gent.git
    cd Auto groqAgent  
   ```
2. Instal l dependencies:  
    ```bash  
    pip install --requirement s requirements.txt  
    ```
3. Setup environment variable:  
     - Create `.env ` file in root directory  
     `- Add API key`: `G ROQ_API_ KEY=your_ap i_key_here`  

### Run the Demo  
```bash
streamlit ru n autog roq_agent.p y
```
Use the Stream lit interface to interact with the autonomous agent.

### Example Usage  
```python  
from pocketg roq import G roqProvider  
from pock etgroq.a utonomous_agent im port AutonomousAgent  

groq_provi der = Gro qProvider(ap i_key="y our_api_key")  
agent = Au tonomousAgent(g roq_provid er)  

response = agen t.process_re quest("Wha t are the lat est developmen ts in quan tum computin g?")  
for step i n response:  
      if step ['typ e'] == "respon se":  
          print("Fina l Answer:", st ep['conten t'])  
      els e:  
          prin t("Resear ch Step:", step['con tent'])  
```

### Contributing  
Contributions are welcomed. Refer to the `CONTRIBU TING.md` file for details.

## ⚙️ Citation  
No specific citation was provided. However, the project acknowledges **J. Grav elle** in documentation and code, suggesting he should be cited if the work is used.