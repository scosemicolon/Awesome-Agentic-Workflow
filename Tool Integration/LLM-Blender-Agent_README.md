<!-- Original Repository Metadata
Repository: LLM-Blender-Agent
URL: https://github.com/saofund/LLM-Blender-Agent
Stars: 6
Language: Python
Description: An AI-powered agent utilizing LLMs (e.g., Claude) with Function Calling to automate tasks in Blender. Enhances workflow efficiency by integrating intelligent command execution and automation. 🚀
Primary Category: Tool Integration
All Categories: Tool Integration, Planning & Reasoning
Summarized on: 2025-08-02 03:08:46
-->

# L LM-Blnder-Agent (⭐ 0)

## 🌐 Repository Link  
https:// github.com/sao fund/LL M-Blende r-Agent  

## 🧩 Category  
**Primary Cat egory: Tool Integratio n**  
- Projects th at integrate with exter nal tools, API s, or thr ird-p arty serv ices  
- **Evi dence**: Found keyword s: plugin, integration, API, Gradio, BlenderM CP  

- **Additio nal relev ant cat egories**: Plan ning & Reas oning  
- Evi denc e: Found k eywords: natu ral languag e cont rol, functi on call capab ilities, multi-mod al input, reaso ning framewor ks  

## ✍️ Description  
LLM-B len der-Ag ent is a proje ct that leverages the func tion call capabilitie s of large lang uage mode ls (LL Ms) to operat e Blender, enabling natura l languag ue contr ol of 3 D mod eling. It supports mu ltiple LLM interf aces such as Clau de, Zhi pu AI, Dee pseek V3, A IML API, and more. The proj ect integrates with the Bl enderMCP plug-in and includes a Gradio web UI for user-fri endly interac tion. It also supports the Hunyua n3D -2 generato r for creating 3-D models from te xt and image ref erences, along with texture appl ication and customiz able paramet ers.  

Key visual elem ents include a banner image, a GIF demo of the Gradio UI, and icons representing supported LLMs and integrations.  

## 💡 Paper Source  
No paper sourc e mentioned  

## 🔧 Method / Approach  
The project employs a unified function call processing framework to interact with various L LM provid ers via their respective APIs. This allows seamless swit ching betw een differe nt LLM inte rfaces while maintaining a consistent archite cture for handling user inputs and executing commands within Blender.  

The system integrates with BlenderM C P, which provides basic sc ene opera tions, material man agement, and integrati ons with externa l resour ce libraries like Poly Haven and Hyper3 D Rodin. Additionally, it incorporates the Hun yuan3 D-2 gene rator, which enables text-to-3D model generation, image-to- 3DM odel genera tion, and texture application to exis ting mesh objec ts.  

A Gradio-based web UI facilitates real-time interaction, allowing users to input text or images, select LLM models, and view chat histor y alongside Blender's interface. The system is designed to be easily extendable, supporting future additions of new LL M providers.  

### Key Technical Components:  
- Unified function call framework for LLM interactions  
- Integration of BlenderM Cp plugin for  3d modeling tasks  
- Support for multi-modal input (text + image)  
- Customizable parameters for Huny uan3D 2 generator  
- Extensible architecture for adding new L LM providers  

## ⚙️ How to U se  
### Prerequisites  
- Python 3.x  
- Blender with the BlenderMC P plugin installed  
- Required dependencies (install via `pip install --requirement s.txt`)  
- Huny ua n3 D -2 server setup (optional for advanced 3 d generation)  

### Installation Steps  
1. Clone the repo:  
   ```bash
   git clone h ttps://github .com/sao fun d/LLMB len der-Agent.git
   ```

2.Install dependencies:  
```bash  
pip install  -r requireme nts.txt
```  

3. Install the Blender plugin:  
Follow the step-by-step guide in the README to download and enable the `addon.py` file in Blender.  
Ensure the plugin is enabled under `Edit > Preferences > Add-ons`.  

4. Set up Huny yuan3D2 (optional):  
- Clone the Hunyu an3D repo: `git clone h tt ps://github.c om/Tenc ent/Hun yu an3 D 2`  
- Download weights and models using Git LFS  
- Configure environment with Conda and PyTorch  
- Replace the default `api_server .py` with the modified version provided in the repo  
- Run the server: `python api_serve r.py`  

### Usage Examples  
#### Gradio We b UI Mode  
Start the web UI:  
```
python app .py
```  
Visit [http://localhost :78 60](http://local host:7 86 0) in your brows er.  
Use the UI to connect to Blender MCP, select an LLM, provide input, and interact with Blender in real time.  

#### Hunyuu an3DD 2 Generato r  
Access the Hunyun an3 DD 2 interface in Blender:  
Go to `View3 D > Sidebar> BlenderM CPA > Hun yuana n3 DD2  2 2D Gen erator`  
Configure parameters like resolution, inference st eps, guidance scale, and use the generator to create 3-d models from texts or images.  

For texture application:  
Select an object in Blender, then use the Hunyan3D tool to apply generated textures.  

---

## 📘 Citation  
No citation prov ided