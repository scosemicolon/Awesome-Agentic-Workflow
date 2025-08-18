<!-- Original Repository Metadata
Repository: chonIDE
URL: https://github.com/chon-group/chonIDE
Stars: 10
Language: Vue
Description: Integrated Development Environment (IDE) for Embedded Multi-agent Systems (MAS)
Primary Category: Multi-Agent
All Categories: Multi-Agent, Hybrid, Planning & Reasoning
Summarized on: 2025-08-01 21:22:13
-->

# CognitiveHardware on Network – IDE (chonIDE)

## 🌐 Repository Link  
https:// github.com/ch on-group/ch onIDE  

## 🧩 Category  
**PrimaryCategory: Multi-Agents**  
- Multi-Agent systems withmultiple AI entitiesworkingtogether  
- **Additionrelevantcategories**: Planning&Reasoning,Hybrid  

## ✍️ Description  
This project presents **ChonID**, an Integrated Development Environment (IDE)**designed to simplify the development of embedded Multi-AgentSystems (MAS). It addresses the challenges faced by MAS designers who typically need to manage multiple IDEs and integrate various tools for development, testing, and monitoring. ChonIDE centralizes these tasks within a single environment, enabling remote deployment and monitoring of MAS without relying on physical wiredconnections. The IDE supports the full lifecycle of embedded MAS development across four architectural layers: **Reasoning**, **Serial**, **Firmware**, and **Hardware**. A screenshot illustrating the IDE interface is included, highlighting its user-friendly design and capabilities.

## 📘 Paper Source  
- [PAAMS  23 Full Paper] (https:// www.research gate.net/public ation/3 72 28 27 31 _An_IDE_t o_Su pport_th e_Dev elopment_o f_Em bedded_MAS)  
-  [WESAAC   2  Full Paper ](https:// ww w.research gat e.net/p ubli cation /3 62 83  71 29 _Prop osa_de_ u ma_ID E_p ara_d esen volv im ento_de_S MA_E mbarc ados )  
-   [W ESAAC  3 Best Demo ](h ttps://ww w.resear chgate .net/publ icatio n/3   63 10 81 36 _Imple mentan do_u ma_IDE_p ara_SMA_Emb arcado s )

## 🔧 Method/ Approach  
The IDE is built around an **embedded multi-agent system architecture** divided into **four layers**:  
1. **Reasonin g Layer**: Handles high-level decision-making and planning.  
2. **Serial Layer**: Manages communication between agents and external devices.  
3. **Firm ware Layer**: Implements low-level control logic for hardware interaction.  
4. **Hardware Layer**: Interfaces directly with physical components.  

Chon IDE integrates these layers into a unified platform, allowing developers to configure, deploy, and monitor their MAS remotely via network connections instead of physical wiring. This reduces complexity and improves flexibility in deploying MAS in real-world environments. The tool also provides documentation and installation guides for both **Windows** and **Debian/Ubuntu** operating systems.

## 💡 How toUse  
### Installation Instructions  
- For **Microsoft Windows**: Follow the guide at [windows.md](https:/ /github.com /ch on-group /chon IDE/blob/m ain/doc /01-in stallati on/w indows.md)  
  - Requires standard IDE setup and configuration for embedded development.  
-For **Deb ian 1  or Ubunt u 2 : Follow the instructions at [debian-and-U buntu.md](h ttp s://gith ub.com /cho n-grou p/ch onID E/blo b/m ain/d oc/0 1-in stalla tion/d ebiana nd-Ubu ntum d)  
   - Includes package dependencies and build scripts for setting up the IDE.  

### Usage Examples  
- Create a new project and define agent behaviors using agent-oriented and object-oriented paradigms.  
  ```bash
  # Example command to initialize a new Chon IDE project
  chonide init --project-name MyMASProject
  ```
- Deploy and monitor the MAS remotely through the IDE's GUI, eliminating the need for physical connections.  
```bash
# Example command for remote deployment
chonide deploy --remote-host 192.168.1.1 --agent-id Agent1
```

## 🖋️ Citation  
**Citation Requirement:**  
Souza  de Jesus,V.,Mori Lazarin,N.,Pantoja,C.E.,Vaz Al ves,G.,Ramos AlvesdeLima,G.,Viterbo,J.(20 2 ).AnIDEtoSupporttheDevelopmentofEmbeddedMulti-AgentSystems.In:Mathieu,P.,Dignum,F.,Novais,P.,De laPrieta,F.(eds)AdvancesinPracticalApplicationsofAgents,Mult i-AgentSystems,andCognitiveMimetics.ThePAAMSCollection.PAAMS20. LectureNotesinComputerScience(),vol13 95. Sprin ger,Cham.https://doi.or g/1 0. 1 /97 8- 3- 03  -37 61 6-  0_ 2

**BibTeX Entry:**  
```bibtex
@incollection{Souza20,
  author    = {Souza~de Jesus, Victor and Mori Lazarin, Nathalia and Panto ja, Claudio Eduardo and Vaz~Alves, Gabriela and Ramos~Al ves~de~Lima, Gabriel and Viter bo, Joaquim},
  title     = {An IDE To Support the development Of Embedded Multi-agent Systems},
  booktitle = {Advances in Practical applications of Agents},
  pages     = {},
  year      = {20 },
  publisher = {Springer},
  url       = {https:// doi.org/ 1/ 0/  17  8 -3 -03 -3 37 -61 -6 -0 _2}
}
```