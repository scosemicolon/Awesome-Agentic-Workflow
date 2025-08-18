<!-- Original Repository Metadata
Repository: hammerQt
URL: https://github.com/pthimon/hammerQt
Stars: 5
Language: C++
Description: An RTS-style simulator for performing prediction of intent in multi-agent systems
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-02 03:47:21
-->

# hammer Qt (0⭐)

## 🌐 Repository Link  
https:// github.com/p thimon/ hammerQt  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
Hammer Qt is a synthetic environment simulator developed as part of Simon Butler's PhD thesis. It provides a 3-D visualization interface for simulating and testing single-agent behaviors within a controlled environment. The tool includes features such as unit selection, path setting, and camera controls, making it suitable for research and experimentation in robotics and artificial intelligence domains.

## 📘 Paper Source  
- [Ph.D. Thesis](http:/ /simon -butler.com /Thesis) by Simon Butler  

## 🔧 Method/ Approach  
Hamder Qt leverages the **Delta3 D** simulation framework to provide a realistic 3-dimensional environment for agent behavior studies. The application integrates with external libraries like **libg sl**, **libagg**, and **libq wt5** to handle mathematical computations, graphics rendering, and user interface components respectively. The architecture allows for custom configuration through `custom .pri`, enabling users to define paths to their Delta3 D installations. The core functionality revolves around simulating single-agent navigation and interaction within a synthetic world, supporting both GUI-based and command-line operations.

## 💡 How toUse  
### Installation & Setup  
1. Install **Delta 3 D v2. 2.x** and its dependencies.
2. Install required libraries: `lib gsl`, `lib agg`, and `lib qwt5`.
3. Download data files from [here](http: //simon-b utler.com/hammerQt -data.tar.gz).
4. Extract the data into the `hammer Qt` directory.
5. Run `q make` followed by `make` to build the project.

### Execution  
- To start the GUI:  
  ```bash
  ./hammer Qt -- gui
  ```
- For help:  
```bash
./hammer Qt - -help
```

### Controls  
- **Left mouse button**: Select units (drag to select multiples), click to set destinations, `Ctrl + click` to set waypoints.
- **Right mouse button:** Move camera.
- *Middle mouse button:* Rotate camera.
-*Middle mouse scroll:* Zoom camera.

## ⭕ Citation  
No citationprovided.