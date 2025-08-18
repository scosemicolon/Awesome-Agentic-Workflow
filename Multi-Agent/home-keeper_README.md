<!-- Original Repository Metadata
Repository: home-keeper
URL: https://github.com/bmp-git/home-keeper
Stars: 9
Language: Scala
Description: An IoT Framework for your home with a Multi-Agent Smart Alarm System on top of it.
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 22:38:38
-->

# homekeeper (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/bmps-git/homekeeper  

## 🧩 Category  
**Primary category: Multi-agent Systems**  
- Multi-Agent Architecture with distributed components interacting through communication protocols  
- **Key evidence**: The project explicitly mentions a "Multi-Agent SmartAlarm System" and includes separate modules like `home-agents`, `mirror-home`, `user-localizer`, etc., which operate independently yet collaboratively.  

## ✍️ Description  
**HomeKeeper** is a comprehensive IoT framework designed for smart home automation, featuring a **multi-agent smart alarm system** built atop an IoT infrastructure. It integrates various components such as device discovery, user localization, and agent coordination via MQTT messaging. The system supports both simulation and real-world deployment with hardware devices like ESP32 and ESP866 microcontrollers.  

The project consists of several submodules:  
- `mirror_home`: Central server managing home state and agent communication.  
-`home_viewer`: Web interface for monitoring and controlling the home environment.  
-_home_agents_: Distributed agents responsible for specific tasks like security monitoring.  
`user_localizer`: Module that tracks user location using WiFi signals.  
-scanner_ esp3*: Hardware integration tools for scanning and configuring IoT devices.  

This project appears to be developed as part of an academic assignment, focusing on pervasive computing and smart city technologies.  

---

## 📘 Paper Source  
No paper sources or academic references were mentioned in the README.  

---  

## 💡 Method / Approach  
The project employs a **distributed multi-agent architecture**, where different components communicate over a network using **MQTT protocol**. Key aspects include:  

- **Centralized Control**: The `mirror_HOME` acts as the central hub, coordinating between agents and providing APIs for interaction.  
-- **Agent-Based Logic**: Each agent (`home-agENTS`) performs specific functions (e.g., detecting motion, tracking user location).  
- Communication Protocol: Uses **MQTTS** for secure message passing between components.  
-Multimedia Integration: Includes web-based interfaces (`home-viewer`) for visualization and control.  
-Hardware Integration: Supports ESP3x microcontrollers for sensor data collection and device discovery.  

Architecture Overview:  
1. **Sensor Layer**: ESP3X devices scan and report environmental data.  
2. **Communication Layer**: MQTT broker facilitates inter-component communication.   
3. **Control Layer**: Mirror-home manages agent interactions and provides API access.  
4. **User Interface**: Web frontend allows users to monitor and interact with the system.  

- This design emphasizes modularity, scalability, and real-time responsiveness, typical in smart home and pervasive computing applications.  

### 🛠️ How to use  
To set up and run **HomeKeeper**, follow these steps:  

#### 1. Prerequisites  
Install the required tools:  
```bash
Java JDK 8uXX
MQTT Broker (e,g., Mosquitto)
Node.js
Python (for user-localize)
```

---

#### 2. Clone Repository  
```sh
git clone git@github.com:bmp-git/Home-Keeper.git
cd home-killer
```

##### 3. Run Components  

**Mirror Home** (central server):  
```shell
cd mirror_home/
./gradlew build
./gradle run
```
> Available at: `http://localhost:`8080`  
> API endpoint: `https://localhost:/api/home`

**Home Viewer** (web UI):  
1) Navigate to `home-viewers/`  
2) Install dependencies:  
   ```shell
   npm install
   ```
3) Start the app:  
    ```shell  
    npm run serve
    ```

**Agents** (run from their respective directories):  
For example, to start home-agENTS:  
```
cd home_agents/
./gralw run
```  
> Connects automatically to mirror-home at `http:localhost:9091`.

**User Localizer** (Python script):  
Run with command line arguments:  
`python main py [PORT][MAIL][COOKIES_FILE]`  
Default port: `8000`  

**ESP32/ESP82xx Scanning Tools**:  
Follow the provided documentation to deploy firmware onto microcontroller boards.  

#### 📌 Notes  
- Ensure all services are running before starting other components. 
- MQTT broker must be configured correctly for inter-component messaging.  
---

## ✅ Citation  
No citation information was provided in the repository or README.