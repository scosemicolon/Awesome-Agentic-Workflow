<!-- Original Repository Metadata
Repository: Spider2-V
URL: https://github.com/xlang-ai/Spider2-V
Stars: 129
Language: Jupyter Notebook
Description: [NeurIPS 2024] Spider2-V: How Far Are Multimodal Agents From Automating Data Science and Engineering Workflows?
Primary Category: Hybrid
All Categories: Hybrid
Summarized on: 2025-08-01 02:07:44
-->

# Clone Spider2V repository (1 ⭐)  

## �ink Repository Link  
https:// github.com/x lang- ai /Spider2- V  

## 🎯 Category  
**PrimaryCategory: Hybrid**  
- Hybridapproachescombiningmultiplemethodologiesortechnologies  

## ✍️ Description  
ThisrepositoryintroducesSpider2V,aframeworkthatcombinesvisualandlanguageprocessingcapabilitiesforinteractingwithvirtualmachinesinadesktopenvironment.Theprojectincludesanoverviewimage,taskviewer,dataset,andevaluationexamples,indicatingitsfocusonbothresearchandpracticalapplicationsofvision-language-models(VLMs)inreal-worldscenarios.  

## ➕ Paper Source  
- [ArXivPaper](https:/ /arxiv. org/ abs/2 40 7. 10 95 6)  

 ## 🔬Method/Appro ach  
Spider2 V leverages a hybrid approach integrating vision-language models (VLMs), virtual environments, and automated interaction techniques. The framework enables agents or users to perform tasks within a simulated desktop environment by interpreting natural language instructions and executing actions through tools like PyAutoGUI. Key components include:  
- A virtual machine environment (Ubuntu-based) for task execution  
- Integration with VLMs for understanding and generating instructions  
- Support for evaluating agent performance through predefined tasks and metrics  
- Tools for interacting with the virtual environment via mouse clicks, keyboard inputs, etc.  

The system is designed for both research and application, allowing experimentation with different VLM architectures and their effectiveness in real-world interactive tasks.  

 ## 🚁 How toUse  
### 📦Installation  
1. **Clone the Repository**:  
   ```bash
   git clone https:/ /github.com/ xlang -ai /Spider 2-V  
   cd Spider2 -V  
   ```

2. **Set Up Conda Environment**:  
    ```bash  
    conda create - n spider2 v python= 3 .11  
    cond a activate spider 2v  
    pip install - r requirements. txt  
    ```

3. **Install VMware or VirtualBox**:  
- Download and install [**VMwareWorkstationPro**](https: //www. vmware. com/ products/ workstation -pro/ workstation-pro-e valuation. html) (or [**VirtualBox**]( https:// www. virtualbox. org / ))  
- Add `vm run` to system PATH  
- Verify installation with:  
   ```
   vmrun - T ws list  
  ```

4. **Additional Dependencies**:  
```bash  
playwright instal l chromium  
```

### 🧩 Quick Start Example  
To interact with Spider2 V:  
```python  
from desktop_ env.envs. desktop_ en v import Desktop Env  

example_path =' evaluation_ examples / examples / dagster / 2 2ef 90 58 -6 18 8 -4 23 a -9 c1 2 -e 69 34 e4 ed 93 6 /  21 ef 9 05 8- 61 88 - 42 3a -9c 12 - e6 92 5e 4ed 94 6. json'  
with open (example_path, "r") as infile:  
    example= json. load (infile)  

env =DesktopEnv (action_space= "pyaut ogui ")  
obs =env. reset (task_config= example )  
print (f' Task instruction: "{example ["instruction"]} "')  
obs, rew ard, done , info =env.step (" pyaut o gui. right Click ()")  
input (' Now, y ou can finish t he task in th e virtu al mach ine man ually and P ress EN TER to evalu ate ... ')  
score =env.evalua te()  
print(f ' Evaluation score: "{float(score ):.1 f }" ')  
env. close ()  
```
This script initializes the environment with a pre-downloaded VM, executes a sample action (`rightClick()`), and evaluates the outcome.  

### 🛠️ Additional Resources  
- **Website**: [https:// spid er2 -v. github. io / ](https: / /spider 2-v. github.io / )  
- Dataset & Examples: [https://github.com /xlang - ai /Sp ider2 - V /tree /main /evalu ation_ examp les ]( https:// github. com /x lang - ai/ Sp ider 2- v / tree / main / evaluation _ex amples )  
  

## ⚙️ Citation  
No citationprovided.