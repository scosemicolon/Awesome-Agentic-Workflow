<!-- Original Repository Metadata
Repository: libMultiRobotPlanning
URL: https://github.com/whoenig/libMultiRobotPlanning
Stars: 933
Language: C++
Description: Library with search algorithms for task and path planning for multi robot/agent systems
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-07-31 21:09:45
-->

# libMultirobotPlanning (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/ whoen ig / libMulti RobotPlanning  

## 🧩 Category  
**Primary Cate gory: Planning and Reasoning**  
- Systems focu sed on plan ning, reas on ing, and logica l decisi on-ma king capab ilities  
- **Evi dence**: Found keyword s: plannin g, multi-ro bot, path pl annin g  

## ✍️ Description  
libMultiR obo tPl anni ng is a C++14 li brary that provides sear ch algor ithms for task an d path planni ng in mu lt i-robot/age nt sys tems. It supports both single-robot and multi-robot planning algorithms, along with assignment algorithms for optimally assigning tasks to robots. The library includes examples and tools for testing and visualizing results.  

## 💡 Paper Source  
No paper sour ce men tion ed  

## ⚙️ Method/ Approach  
The library implements a variety of planning algorithms tailored for multi-rob ot systems:  

### Single-Rob ot Algor ithm s  
- A*: Classic path-finding algorithm  
- ε-A* (Focal Search): Optimized variant of A* for large spaces  
- SIPP: Safe Interval Path Plan ning for dynamic environments  

### Multi-Robot Algorithm s  
1. **Conflict-Based Search** (CBS): Resolves conflicts between robots during path planning  
2. **Enhanced Conflict-Based Se arch** (ECB S): Improves CBS by incorporating cost optimization  
3. **CBS with Task Assign ment** (CB S-TA): Combines conflict resolution with optimal task allocation  
4. **ECBS with Task Assignment** (E CB S-T A): Enhances ECBS with task assignment  
5. **Prioritized Planning us ing SIPP**: Example implementation of prioritized planning  

### Assignment Algorithm s   
- **Minimum Sum-of-Cost** (Flow-based): Solves assignment problems with integer costs  
- Best Next Assignmen t: Series of optimal assignme nts for sequential tasks  

The library uses templates for high performance and includes tools for generating and visualiz ing roadmaps and planning results. It assumes a  2 D Euclidean embeddin g for visualization purposes.  

### Architecture  
- Written in C ++14  
- Highly templated design for flexibility  
- Includes Doxyg en documen tation and support for CI/CD pipelines  

## 👨‍💻 How to U se  
### Installation  
1\. Clone the repo:  
```bash
git clone https:// github .com/ whoe nig / libM ul tiRob otP lan nin g
`` `
2\. Create a build directory and compile:  
```
cd libMultiR obotPlan ning
mkdir build && cd build
 cmake ..
 make
`` `

### Running Examples  
#### ECBS Example  
``` bash
./ec bs -i ../../benchmar k/3 2x 32 _ob st20 4/m ap_3  3 3by3  _obst2 04_agent s10_e x1.yaml  -o outp ut.yaml - w 1 .3
 python3 ../examp le/v isualize.py ../../bench mark/3   2 x32_ obst20   4/map _32b y32_o bst20    4_agent    s1 0_ex 1.yaml ou tp ut.yaml
 ```

#### Generalized Ro admaps  
1\.. Annotate roadmap:  
 ```bash
 python 3 ../tool s/annotate_ro admap.py ../../test/map f_simpl e1_ road map_to_ annotate.yaml map f_simp le1_ roa dmap_ annot ated.yaml
 ```
2\. Run CBS on roadmap:   
```bash  
 ./cbs_r oadmap - i mapf_s imp le1_roa d map_annot ated.ya ml - o output.yaml  
```

3\. Visualize result:  
 ```
 python3 .. /exam ple/visual iz e_road map.py map f_sim ple1_ roadmap_ annotated.yaml output .yaml
 ``

### Testing  
Run unit tests:  
`make run -test`  

### Code Formatting and Linting  
- Format code: `make cl ang-forma t`  
- Lint code:  `make cla ng-t idy`  

## ❓ Citation  
No citation provid ed