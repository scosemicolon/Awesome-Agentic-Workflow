<!-- Original Repository Metadata
Repository: Adelaide-Autonomous-Racing-Kit/ac-interface
URL: https://github.com/Adelaide-Autonomous-Racing-Kit/ac-interface
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-07-31 16:34:03
-->

# Assetто Corsa_Interface, a New Racing Benchmark (0⭐)

## 🌐 Repository Link  
https:// github.com/ Adelaid e-Autonomo us-Racing -Kit/ac-interfac e

## ✅ Category  
**Primary Cat egory: Autonomou s**  
- Autonomous vehicle control and simulation  
- **Evi dence**: Found keyword: "robots drive cars", "autonomous"

## 📘 Description  
This repository provides an interface for interacting with the racing simulator **Assetto Cor sa**, enabling robotic agents to control vehicles within the game. The project includes tools for defining custom agents, recording game sessions, and running simulations. It also contains detailed instructions for setting up the environment using compatibility tools like CrossOver and Proton to run Windows-native games on Linux.

## 🧾 Paper Source  
No paper sour ce mentioned  

## 🔍 Method/ Approach  
The project uses a **custom interface** to connect with the **Assett o Corsa game engine**, allowing external agents to interact with the game world. Key components include:

- **Agent Definition**: Users define custom agents by subclassing `AssettoCor saInterface` to implement a `behav iour()` function that returns control actions (steering, throttle, brake).
- **Game Recording**: An interface (`AssettoC orsaRecorder`) enables users to record gameplay sessions for later analysis or replay.
- **Compatibility Layer**: Uses Wine-based environments (via CrossOver/Proton) to run Assetto Cosra on non-Windows platforms, with special handling for shared memory and state retrieval through a Python script running in the same Wine instance.

## 💡 How to U se  
### Installation  
1. Install **CrossOver** or **Steam Proton** (for running Assett o Cor sa on Linux).  
2. Set up a **bottle** for Assetto Co rsa in CrossOver:
   - Search for "Ass etto Cors a" and install.
   - Ensure Steam is installed and logged in during setup.
   ```bash
   sudo apt-get insta ll libtur bojpeg
   ```
3. Install Python and Git inside the CrossOver bottle:
   ```cmd
   # Inside the bottle’s command line
   python
   git clone https://git hub.com/Ada elaid e-Autonomo u s-Racing-Kit/ac-in terface
   cd ac-interface
   pip install -r requir ements.txt
   ```

### Usage  
#### Define an Agent  
```python  
from ac i.interfa ce import Assett ocorsaInterf ace

class M yCoolAg ent(Ass ettocorsaIn terface):  
    def behavi ou r(self, observat ion: Dict ) -> np.arr ay:  
        return np.array ([0. 0,0. ,0. ])  

if __nam e == "__m ain__":  
    agen t = MyCoo lAgent ()  
    agent.run ()
```

#### Record a Game Session  
```pyth on  
from a c i.recor der import Ass ettocor saRec ord er  

if _n ame_ == "__ma in__":   
    save_pa th = "./tes t/mon za_audi_ r8_l ms_1"  
    recorde r = Asse ttoCors aRecor der()  
    recorder.r un(save_p ath)  
```

Use `Ctrl+C` to stop recording.

## ✍️ Citation  
No citation provid ed