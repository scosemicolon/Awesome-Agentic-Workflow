<!-- Original Repository Metadata
Repository: carla_data_collection
URL: https://github.com/Tom-Huang/carla_data_collection
Stars: 23
Language: Python
Description: set sensors on an autonomous agents(a vehicle) in carla and collect albedo, depth, reflection vector, semantic data and rgb image
Primary Category: Autonomous
All Categories: Autonomous, Tool Integration, Reflection & Adaptation
Summarized on: 2025-08-01 13:25:04
-->

# README 0 ⛔

## 🔖 Repository Link  
https:// github.com /Tom-Huang /carla_data Collection  

## 🧩 Category  
**PrimaryCategory: ToolIntegration**  
- Projectsthatintegratewithexternaltools,APIs,orthird-party services  
- ** Evidence**:Foundkeywords:plugin  

## ✍️ Description  
Thisrepository providesa setof scripts for collectingandprocessing datausingCARLA simulator(version0. 9. 4). It includessteps for generatingsemanticimages, lidarpointclouds, andprocessing these datainto labeledpoint clouds. Theproject alsoincludesvisualization tools andscripts for convertingbetween formats like.npy and.png. Visualizations suchas original andlabeledlidar imagesare includedto demonstrate theoutput.  

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
Theproject leveragesCARLA's simulation environment to collectmulti-view semantic images(front, left, right, rear) andlidar point clouds. It usescustom Python scripts to:  
1. ModifyCARLA by copying plugins and recompiling.  
2. Generate images andpoint clouds via Python API.  
3. Convert.npy files to.png for visualization.  
4. Processlidar data to create semanticpoint clouds by labelingpoints based onsemantic segmentation.  
Theapproach relieson integration withCARLA’s API andthird-party libraries like`plyfile`.  

## ⚙️ How toUse  
1.Installdependencies:  
   ```bash  
   pip install plyfilenumpy  
   ```

2.Copy files from `"poseproce seffect"` to CARLA's plugin directory and recompile CARLA.  

3.Place `"collect_albedodepth_normal.py"` in CARLA’s Python API examples folder and run:  
    ```bash   
    python collect_albedo depth_normal.py  
    ```

4.Convert `.npy` semantic images to `.png` for visualization:  
     ```bash    
     python npy 2png. py  
     ```

5.Process lidar data into labeled point clouds:  
      ```bash     
      python add_lidarlabe l.py  
      ```

6.Results will be saved in:  
       `carla_roo t_folder/Pyth onAPI/examp les/images` and `./da ta/for_train ing/.../Lidar/labe led/`.  

7.Visualize output using provided images:  
  - `lidars.png`: Original lidar view  
  – `lidarlabeled.png`: Labeled lidarpoin t cloud  

## 👨‍💻 Citation  
No citationprovided