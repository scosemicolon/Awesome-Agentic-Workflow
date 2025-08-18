<!-- Original Repository Metadata
Repository: Polaris
URL: https://github.com/cyrilzakka/Polaris
Stars: 26
Language: Swift
Description: Data collection and evaluation framework for on-device agents
Primary Category: Human-in-the-Loop
All Categories: Human-in-the-Loop
Summarized on: 2025-08-01 12:04:55
-->

# Poloris (0⭐)

## 🌐 Repository Link  
https:// github.com/cylrzakka /Polarus

## 💡 Category  
**PrimaryCategory: Human-In-The-Loop**  
- Tools that involve direct human interaction during the execution or training of AI systems  
- Frameworks that enable real-time monitoring, control, or feedback from users  

## 📘 Description  
Polarix is an open-source framework for macOS designed to support the training, testing, and deployment của AI agents through data collection mechanisms such as screen capture、keystroke logging、and mouse tracking. The tool provides an interactive shell for deploying AI agents and includes features like real-time data recording and visualization. It emphasizes user privacy by relying on official macOS API and requiring explicit user permissions for data collection.

The repository contains screenshots and visual previews of the interactive interface, including a screenshot of the shell environment and examples of commands executed within it.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔍 Method/ Approach  
Polarity leverages macOS-specific frameworks and APIs to achieve its functionality:
- **Key Logging**: Utilizes low-level_hid APIs to ensure compatibility with future macOS versions.
- **Screen and Audio Capture**: Built on Apple's ScreenCaptureKit框架, providing high-quality recording capabilities.
- Mouse Tracking: Uses `NSEvt.mouseLocation` to track mouse movements in real time.
- Interactive Shell: A Swift-based command-line interface allows users to interact with the system directly, executing commands like taking screenshots, retrieving mouse positions, and moving the cursor.

All functionalities are implemented with a focus on user privacy, requiring explicit permissions before initiating data collection activities.

## ✅ How toUse  
### Installation & Setup  
1. Clone the repository:  
   ``` bash  
   gitclone https:// github .com /cyril zakka /Polaris .git  
   cd Polarix  
   ``  
2. Ensure you have Xcode version 14.0+ and macOS 25.1+ installed.  

### Data Collection  
1.Open `Polarity.xcodeproject` inXcode.  
2.Select your developmentteam in the项目settings.  
3.Build and runthe project (Cmd + R).  
4.Click "StartCapture" inthe menubar icon to initiate data collection。  

Data will be saved in a structured directory with files containing video recordings and event logs.  

#### InteractiveShell Usage  
1.Navigate to the `Shell` directory:  
```bash  
cd Shell  
swiftc polarix.swift - o polarix  
chmod +x polari x  
./polarix  
```  
2.Execute commands in the shell:  
- `shot`: Takes a screenshot.  
-`pos`: Displays current mouse position.  
`move x y`: Moves the mouse to specified coordinates.  

## ⚙️ Citation  
No citation information or academic attribution details were provided in the repository.