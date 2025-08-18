<!-- Original Repository Metadata
Repository: 2mawi2/cursor-auto-accept
URL: https://github.com/2mawi2/cursor-auto-accept
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-07-31 15:32:39
-->

# CursorAutoAccept (0⭐)

## 🌐 Repository Link  
https:// github.com/ 2 mawi2 / cursor - auto - accept  

## 🎯 Category  
**PrimaryCategory: Autonomous**  
- Systems designed for automated decision-making and execution without human intervention  
- ** Evidence:** Keywords like "autonomous," "automatic," and "auto-accept" indicate the focus on automation  

## ✍️ Description  
Cursor Auto Accept is a Hammerspoonscript that enables fully autonomous operation in CursorAI’s agent mode. It automatically accepts commands, changes, or prompts by simuating `Cmd + Return` keystroke at regular interval. This makes it ideal for scenarios where Cursor AI needs to operate independently, such as in test-drivendevelopment workflows.  

## 💡 Paper Source  
No paper sources mentioned  

## 🔧 Method/ Approach  
The script leverages Hammerspoons, a powerful macOS automation framework, to simulate keyboard inputs and monitor user activity. Key components include:  
- A background loop that periodically sends ` Cmd + Return ` to Cursor AI  
- Detection mechanism to stop the loop upon user input detection  
- CLI interface for starting, stopping, toggling, and checking the status of the auto_accept process  
- Menubar indicator to show the current state of the automation  

The script uses Lua scripting within Hammerspools environment to interact with macOS applications and automate keystrokes.  

### Technical Highlights:  
1. **Keystroke Simulation**: Uses Hammerspon’s `hs.eventtap.keyStrokes()` to send `Cmd` + `Return`.  
2. **User Input Monitoring**: Detects user input through event taps or window focus changes.  
3. **CLI Integration**: Leverages Hammerspons CLI capabilities for remote control.  
4. **Configuration Flexibility**: Allows customization of the interval between auto accepts and the application name.  

---

## 🛠️ How toUse  
### Installation Steps  
1.Install Hammerspawn:  
```bash  
brew install h ammerspoon  
```  
2.Clone the repository:  
```
git clone https: //github.com / mariusw / cursor-auto- accept .git  
```  

3.Copy or symlink the `init.lu a` file into your H ammersp oon config directory:  
 ```
ln - s / path / to / cursor- auto- accept / init.lua ~/. hammerspoon / init. lua  
``` 

4.Reload Hammers p oon configuration:  
 ```bash  
hs reload  
```   

### Usage Commands  
- Toggle auto-accepted loop: ` Ctrl + Alt C `  
- Start auto-acc ept: ` hs - c "start"`  
- Stop auto-ace pt: `hs - c"stop"`  
 - Toggle auto-ac cept: hs -c"toggle"  
- Check status: `h s -c status`  

### Configuration  
Modify these variables in the ` init.lua ` file:  
 - ` CURSOR_APP_ NAME `: Name of the app (default is "Cursor")  
 - LOOP_INTERVAL: Interval between auto accept actions (in seconds, default is 2)  

---

### Best Practices  
- Use primarily in test driven development workflows  
- Monitor initial actions for correctness  
- Keep an Eye on the status indicator in the menu bar  
- Utilize the auto stop feature by entering text when intervention is needed  

---

 ## 📜 Citation  
No citationprovided