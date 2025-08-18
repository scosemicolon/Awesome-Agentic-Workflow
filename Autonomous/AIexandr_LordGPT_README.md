<!-- Original Repository Metadata
Repository: AIexandr/LordGPT
URL: https://github.com/AIexandr/LordGPT
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-07-31 16:06:09
-->

# Lordgpt (0 stars)

## 🌐 Repository Link  
https:// github.com/Aiexandr/lordgpt

## ✅ Category  
**Primary category: Autonomous**  
- **Autonomous systems capable independent operation**  
  - **Evidence:** Found keywords such as "autonomous AI assistant" and "fully capable of performs tasks on his own"

## 📘 Description  
LordGpt is an autonomous AI assistant designed to perform a variety of tasks independently. It can browse the internet, read/write local files, generate Python scripts, search Google, produce formatted PDF reports, and utilize multiple APIs simultaneously. Unlike traditional AI agents, LordGpt relies heavily on prompt engineering rather than complex coding, making it highly dependent on well-crafted prompts for task execution.

## 🧾 Paper Source  
No paper sources or academic references mentioned.

## 🔍 Method/ Approach  
The system operates through **prompt engineering**, where tasks are executed via carefully crafted prompts rather than traditional programming. This approach allows the AI to perform functions like web browsing, file manipulation, and report generation without explicit coding. The implementation avoids using standard libraries like OpenAI, instead building custom solutions for performance optimization. Key features include support for both Azure and openai APIs, allowing users to switch between providers to reduce timeout issues.

## 💡 How to use  
### Installation Steps (Windows)  
1. **Enable WSL**: Run `dism.exe / online / enable-feature / featurename: Microsoft-Windows - Subsystem-Linux`  
2. **Install WSL** by running `wsl -- install`  
3. Choose a Linux distribution via the Microsoft store  
4. Start the Linux environment  

### Post-installation Commands  
```bash
ls /home/$USER
sudo apt update
sudoapt upgrade
sudo/apt install pip
sudo/aptd install wk htmltopdf  
git clone [GITURL]  
cd LordGtp  
pip install - r requirements.txt  
cd /tmp/  
wget https:// chromedriver.storage .googleapis.com/ 2. 37 / chromedriver_ linux64 .zip  
unzip chromedriver_linux64 zip  
sudo mv chromedriv er / usr / bin / chromedrive r  
wget http s:// dl .google .com / linux / direct / google - chrome - stable _ current _ amd64 deb  
sudo dpkg i google -chrome -stable _ current_ amd6 4 deb   
sudo apt get install - f  
mv /usr /bin / google-chrom e /usr/b in / google chrome  
```

### Verification  
Run `google-chrome-- version` and `which google-chromium` to confirm installation.

## ⚙️ Citation  
No citation information provided.