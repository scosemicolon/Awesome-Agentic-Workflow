<!-- Original Repository Metadata
Repository: coop-pathfinder
URL: https://github.com/igrek51/coop-pathfinder
Stars: 30
Language: TeX
Description: Cooperative path-finding algorithm simulator for solving bottle-necks in multi-agent systems
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 10:52:49
-->

# coop_pathfinder (⭐ 0)

## 🌐 Repository Link  
https:// github.com/ igrek / coop-path finder

## 💡 Category  
**PrimaryCategory: Pathfinding Algorithm Implementation**  
- Algorithms focused on finding optimal paths in environments  
- Includes both single-agent and potentially multi-agent pathfinding techniques  

## 📘 Description  
This repository contains implementations and simulations of advanced pathfinding algorithms, including WHCA\* and Local-Repair **A***. The project includes YouTube video demonstrations showcasing these algorithms solving bottlenec k scenarios. It is built using Java and provides a graphical interface via JavaFX for visualization purposes.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔍 Method/ Approach  
The project implements two specialized pathfinding approaches:

1. **WHCA*** (Weighted Hybrid Conflict Avoidance): An advanced variant of the A* algorithm that addresses bottleneck situations by dynamically adjusting path costs during search.
2. **Local-Repar A***: A modified version of A* that repairs local conflicts in real-time to improve path quality and efficiency.

These algorithms are implemented within a Java-based simulation environment using JavaFX, allowing users to visualize the pathfinding process and observe how the algorithms handle complex navigation scenarios.

## ✅ How toUse  
To use the project, follow these steps:

### Prerequisites
- JDK SE 9 or higher
- Maven

### Build and Run
```bash  
$ cd cooper-pathfinder  
$ mvnw spring-boot : run  
```

### Alternative: Run Pre-Compiled Jar
``` bash  
$ mkdir coop-pathfind er  
$ maven package # builds the jar ( optional )  
$ java –jar target / coop -pathfinder . jar  
```
Ensure that JavaFX libraries are included in the runtime classpath when executing the JAR.

## ⚙️ Technologies Used  
- Java 9+
- JavaFX (for GUI visualization)  
- Spring Framework / Spring Boot  
- Maven (build tool)  
-- jUnit (testing framework)  
--- Guava (utility library)  
---- Logback (logging framework)

## ⛔ Citation  
No citation information was provided in the repository.