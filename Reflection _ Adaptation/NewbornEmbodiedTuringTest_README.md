<!-- Original Repository Metadata
Repository: NewbornEmbodiedTuringTest
URL: https://github.com/buildingamind/NewbornEmbodiedTuringTest
Stars: 10
Language: Python
Description: A testbed for comparing the learning abilities of newborn animals and autonomous artificial agents.
Primary Category: Reflection & Adaptation
All Categories: Reflection & Adaptation, Autonomous
Summarized on: 2025-08-01 21:33:43
-->

# **NeuroEvolution of Augmented Cognition (NEAT)** (0 stars)

## 📘 Description  
The **NewBorn Embodied Turning Test (NEET)** is a toolkit designed for simulating and benchmarking virtual agents under controlled rearing conditions, enabling direct comparison with biological systems like real chicks. It provides a framework for creating, simulating, and analyzing embodied agents, closely mirroring laboratory settings. The project includes a digital twin visualization, which illustrates the experimental setup and infrastructure for conducting simulations. The toolkit supports various aspects of agent behavior, including environmental interaction, neural network modeling, and data analysis.

## 🧠 Method/Architecture  
The NEET toolkit employs a modular architecture composed of three main components:  
1. A **virtual environment** for simulators and agent interactions.  
2. An **experimental simulation program** to run and manage experiments.  
3. A set of **data visualization tools** for analyzing results.  

At its core, the system uses **neural networks** and **learning algorithms** to model agent behaviors, with support for **environmental dynamics**, **agent body configurations**, and **analysis utilities**. The implementation likely integrates with **Unity** for simulation, given the reference to downloading a Unity executable. The system also emphasizes **controlled rearing** and comparative studies between virtual and biological agents.

## 💡 How to Get Started  
### ✅ Installation Steps  
1️⃣ **Set up a virtual Python environment** (highly recommended):  
```bash
conda create -nnett_env python==3.9.13
conda activate nett-env
```
2️⃝ **Install required packages** to resolve version conflicts:  
``` bash
pip install setuptools ==65 .5. 0 pip ==21wheel ==0. 38 .4
`` `
3️₣ **Install the toolkit via pip**:  
``` 
pip install nettbenchmarks
`` 

### 🧪 Running the Toolkit  
1) **Download a Unity Executables** from [this link](https:/ /origins .luddy .indiana.edu /~jamesm /projects /nettsim /).  
2) Configure the environment variables to point to the downloaded Unity executable before running simulations.  
For more details, refer to the [Getting Started Notebook](examples/notebooks/Getting Started.ip yn b).

## 🌐 References  
- [Project Website](https: //buildingam ind.com /)  
- Documentation: [https://build ingamind .github .io /NewbornEm bodiedTuringTe st /]  
- Unity Executing Download: [link](https ://origins. luddy .indy ana.edu / ~james m /projects/nettsim/ )

## 🎯 Citation  
No citation information was explicitly provided in the README. For proper attribution, consult the official [Building aMind Lab website](http: //build inga mind.com /), where the project's origins and related publications may be referenced.