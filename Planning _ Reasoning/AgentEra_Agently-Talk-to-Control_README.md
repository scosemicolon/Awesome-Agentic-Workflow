<!-- Original Repository Metadata
Repository: AgentEra/Agently-Talk-to-Control
URL: https://github.com/AgentEra/Agently-Talk-to-Control
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-07-31 16:48:29
-->

# Agately-Talk-To-Control (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/ AgentE ra/ Agently -Talk -To -Control  

## 🧩 Category  
**PrimaryCategory: Planning&Reasoning**  
- Systemsfocusedonplanning,reasoning,andlogicaldecision-makingcapabilities  

## ✍️ Description  
Agently - Talk - To - Control is anopen-sourceprojectthatdemonstrateshowtoimplementanagenticworkflowusingtheAgentlyAIapplicationdevelopmentframework. Theprojectshowcaseshowtoanalyzeuserrequirementsin naturallanguageanddecidetoreplywithcurrentenvironmentinformation,executeoperationplans,orrejectrequests. Itisdesignedforuseincaseslikeinputunderstandingmodulesforsmarthomes,auxiliarymodulesfornon-verbalcommunicationdevices,andotherscenariosrequiringcomplexactionplanning. The project includes aGradioUIforinteraction and providesinstructionsfor extendingcontrollerfunctionality.  

## 💡 Paper Source  
No paper sourcementioned  

## ⚙️ Method / Approach  
The project leverages the Agently AI framework to build an agentic system capable of analyzing natural language inputs and making decisions based on environmental data. The system supports three main functionalities:  
1. Directly answering user questions using existing environment information.  
2. Creating and executing multi-step operation plans involving various actions.  
3. Rejecting user requests with explanations or suggestions.  

The system uses YAML configuration files (`SETTINGS.yaml`) to define initial statuses of controllable components and their corresponding controller functions. These functions are implemented in Python scripts (`controllers/controllers .py`) and are linked through structured YAML configurations that specify input parameters, descriptions, and environment interactions.  

Key features include:  
- A modular design allowing easy extension of new controllers and actions.   
- Integration with external models via API keys.  
- Interactive UI via Gradio for real-time testing and demonstration.  

### Example Controller Function  
```python
def control_light_ power(light_name,target_power):  
    power_status= ("Off","On")  
    print(f"...[Turn On / Off Light]:{light_name}->Power:{power_status[target_ power]}")  
     return {"light_name ": light_name,"power":target_power}
```

## 🛠️ How toUse  
1️⃣ Clone the repository:  
```bash  
git clone https:// github. com/ Agent Era/ Agely -Talk- To -Control. git
```

2️⃝ Configure the model settings:  
Edit `SETTINGS. yaml` to provide your model’s API key or switch between supported models.  

3️₣ Run the application:  
Execute the Python script:  
```
python app. py
```
4️⁴ Access the Gradio interface:  
Open your browser at `http: //12 7. 0. 1: 78 60 /` to interact with the system.  

5️⒌ Extend functionality:  
Add new components by updating `SETTINGS.yml` with their initial states and defining new controller functions in `controllers / controllers.py`. Ensure the YAML configuration aligns with the function definitions.  

Example YAML Configuration for Lights:  
#### Initial Status  
```yaml  
INITIAL_STATUS:  
    light_status:  
        light_a:  
            power:1  
            brightness:50  
        ligh t_b:  
             power:0  
             brightness:60
````

#### Controller Definitions  
```yml  
CONTROLLERS:  
   control_light_powe r:  
       desc:"turn on/or off a tar get light"  
       args:  
           light_name:  
               $type:"'light_a','light_b'"  
               $$desc:"[Required]"  
           target_power:  
              $type:int  
              $$desc:="[Required] 0 -Off,  1-On"  
      func:"control_light_p owe r"  
     get:-"light_status"  
    set:"light_status. < $light_name >. power":"<$power>"  
```

### Example Usage  
After setting up, you can interact with components like lights through the GrADIO UI, issuing commands such as:  
"Turn on light_a" or "Set brightness of light_b to 75".  

## 👨‍💻 Citation  
No citationprovided