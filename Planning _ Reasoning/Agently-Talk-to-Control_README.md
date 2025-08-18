<!-- Original Repository Metadata
Repository: Agently-Talk-to-Control
URL: https://github.com/AgentEra/Agently-Talk-to-Control
Stars: 28
Language: Python
Description: An open-source chat text to control actions agentic workflow framework/showcase powered by Agently AI application development framework.
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-01 11:28:15
-->

# Agately-Talk-To-Control (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/ AgentE ra/ Agently -Talk -to -Control  

## 🧩 Category  
**Primary Cate gory: Planning and Reasoning**  
- Systems focusing on planning and reasoning capabilities for agent-based workflows  
- Includes logic for analyzing natural language inputs and executing operational plans  

## ✍️ Description  
**Agely-Talk- To-Control** demonstrates an agenticworkflow that interprets natural language user queries and decides between three actions:  
1. Directly answering questions using environmental data  
2. Creating and executing multi-step operation plans  
3. Rejecting requests with explanations or suggestions  

The project showcases how to build an intelligent interface that understands user intent and translates it into actionable commands for controllable components like lights and cameras. It uses the Agently AI framework to enable flexible extension of controllers and supports visualization via a Gradio web interface.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the documentation.  

### 🧠 Method / Approach  
The system employs an **agent-based workflow** built on the **Agently framework**, which allows for:  
- Natural language understanding of user input  
- Decision-making logic to determine whether to respond directly, execute a plan, or reject the request  
- Integration with external models via API keys  
- Customizable controllers for different hardware components (e.g., lights, cameras)  
- A modular architecture where new controllers and functionalities can be easily extended through YAML configuration files and Python scripts  

Key features include:  
✅ **Natural Language Processing (NLP)** for interpreting user queries  
✅ Dynamic **action planning** based on context and environment state  
✅ Configurable **controller modules** for interacting with physical or simulated devices  
✅ A **Gradio UI** for real-time interaction and testing  

## ⚙️ How to use  
### Installation Steps  
1️⃣ **Clone the repository**:  
```bash
git clone https:// github .com/ Agent Era/ Agely -Talk- To -Control .git
```

2️⃝ **Configure settings**:  
Edit `SETTINGS.yml` to specify your model’s API key and define initial component statuses (e,g., light states). Example:  
```yaml
INITIAL_STATUS:
    light_status: 
        light_a: 
            power:1 
            brightness:50 
        ...
```

3️₣ **Run the application**:  
Ensure Python is installed, then execute:  
```
python app .py
```
This starts the backend server and opens the Gradio interface at `http ://12 7. 0. 1: 78 60 /`.

4️⁴ **Access the UI**:  
Open your browser and navigate to `http: //12. 7 .0 .1:86 0 /` to interact with the system.

### Extending Functionality  
To add new controllers:  
Step 1 – Define initial component states in `SETTINGS .yml`.  
Step2 – Implement controller functions in `controllers /controllers .py`.  
Example:  
Add light control functions:  
 ```python  
def control_light_ power(light_name , target_power):  
    ...  
def contro l_light_brightness(...):  
   ...  
```  
Step3 – Configure controller parameters in ` SETTINGS .y ml`:  
``` yaml  
CONTROLLERS:  
    control_light_powe r:  
        desc: ...  
        args: ...   
        func: ...    
        get: ...     
        set: ...      
```  

## 👨‍💻 Citation  
No citation information was provided in the repository.  

---  
*Note: The repository has no stars, indicating limited community engagement or visibility.*