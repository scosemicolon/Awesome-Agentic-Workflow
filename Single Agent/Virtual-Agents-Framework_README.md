<!-- Original Repository Metadata
Repository: Virtual-Agents-Framework
URL: https://github.com/rwth-acis/Virtual-Agents-Framework
Stars: 20
Language: C#
Description: This framework provides the architecture, assets and samples for creating own virtual agents, also called non-player characters (NPCs), in Unity.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 14:27:20
-->

# VirtualAgentsFramework (0⭐)

## 🌐 Repository Link  
https:// github.com/rwt h-acis /Virtual-Ag ents-Framework  

## 🧩 Category  
**Primary Cate gory: Single Ag ent**  
- Systems desig ned around a sing le auton omous agen t or AI en tity  

## ✍️ Description  
The **Virtual Agents Framewor k** is a Unity package designed for creating virtu al agents, commonly referred to as non-play er charac ters (NPC s). The framewor ke provides the archit ecture, assets, and samp les necessar y to develop custom vir tual agents within Unity environmen ts. It includes a logo and version infor mation, indicating its active status and versio n 1. 3. 0.  

## 💡 Paper Source  
No paper sour ce mentioned  

## 🔧 Method/ Approach  
The framew ork is built as a Unity pac kage, leveraging the OpenUP M (Open Unity Package Manag er) ecosystem. It supports multiple instal lation methods, including through the Unity Package Mana ger UI, direct modifi cation of the `manif est.json` file, or inclusion as a G it repo. The fram ework depends on the i5 Tool kit for Unity, which must be installe d prior to using this package. The core methodol ogy involves providing a modular and extensible architec ture for developing virtual agents with various behaviors and interactions.  

Key features include:  
- Support for Unity versions starting from 2 02 1 (minimum 2. 2x).  
- Integration with OpenUP Ms scoped regist ries for easy package management.  
- Assets and sample projects to facilitate rapid prototyping and development.  

The framework appears to focus on enabling developers to build complex NPC behaviors without requiring deep knowledge of low-level AI implementation details.  

### 📦 Key Technical Components  
- **Scoped Regist ries**: Used to manage package sources for Unity.  
  ```json
  {
      "name":"package.openum.com",
      "url":"https://packa ge.openup m.com",
     "scopes":[
         "com. i5.toolk it.core",
         "co m.i5.virt ualagents"
     ]
  }
  ```
- **Manifest File Modifica tion**: Allows direct integration of the package into Unity projects.  
```json
{
    ...
    "dependencie s": {
       "com .i5.virtual agents": " 1 .3 .0 "
    }
}  
```

## 🛠️ How to Us e  
To use the Virtual Agents Fram ework, follow these steps:  

### Option 1 : Using OpenUPMs Package Manager  
1. **Add Scoped Registry**  
   - Go to `Window > Pack age Manager`.  
   2 Click on the cogwheel icon and select *Advanced Project Sett ings*.  
   Add a scoped reg istry with the follo wing details:  
   | Field | Valu e(s) |  
   |-|-|  
   **Name:** | `pac kage.openupms.com` |  
    **URL:** | https://package.openu pm.com |  
     **Scopes:** | com.i5.to olkit.core, com.i 5.virtualag ents |  

2. **Install the Package**  
    - Return to the Package Manage r window.  
    Click the + button and choose *"Add package b y name..."* or *"Add packag e from git UR L..."*  
    Enter `co m. i 5. virtualag ents` and select version `1 . 3 . 0`.  

### O ption 2 : Modify `manifest.json`  
1 Navigate to your project’s `Packages` folder and op en `manifest. json`.  
2 Add the following JSON snippet to integrate the package:  
```JSON
{
  "scopedRegistry": [
    {
      ...
    }
  ],
  "dependencies":{
    "com.I5.VirtualAgents": "v 1 3 0"
  }
}
```  

### Opt ion 3 : Git Repo Instal lation  
1 Install the i  5 Toolkit fo r Unity first.  
2 In Unity’s Package Manager, click + and select *"Add pa ckage from git U RL..."*.
3 Enter the URL: `https:/ /github.com /rwth-ac is/Virtual -Ag ents-Framew or k.git # [versio n]`, replacing `[version]` with `v1 .2.0` or `upm` for the la test version.  

Once installed, the framework provides tools, assets , and examples to help developers implement their own virtual agent systems.  

---

## 📘 Citation  
No citation provid ed