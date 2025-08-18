<!-- Original Repository Metadata
Repository: StorytellingAgent
URL: https://github.com/HKUSTGZ-AASG/StorytellingAgent
Stars: 5
Language: Python
Description: Official repository of "Sharp School: Multi-Agent System for Narrative Storytelling Games", developed by HKUSTGZ RBM 2nd Cohort Group 44-3 @HKUSTAASG
Primary Category: Human-in-the-Loop
All Categories: Human-in-the-Loop, Multi-Agent
Summarized on: 2025-08-02 04:05:44
-->

# SharpSchool - Interactive Text Adventure Game (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/HKGUZ-AAGS/StorytellinAgent  

## 🧩 Category  
**PrimaryCategory: Human-In-The-Loop**  
- Systems that require human interaction and feedback during operation  
- ** Evidence:** Found keywords like "interactive", "natural language interaction", and "dialogue system" which indicate active user involvement in the storytelling process  

## ✍️ Description  
This is an interactive text-based adventure game featuring a time-loop mechanic where players must solve complex puzzles, converse with characters, and ultimately save their peer within a constrained timeframe. The game includes multiple endings and a dynamic dialogue system that evolves based on player choices. A framework image (`V1.1.jpg`) is included, likely representing the game's structure or interface design.  

## 💡 Paper Source  
No paper sources or academic references were mentioned in the README.  

### 🧠 Method/ Approach  
The game utilizes a combination of backend and frontend technologies to deliver an immersive experience:  
- Backend: Built using **FastAPI**, **OpenAI GTP API**, and **Python 3.x**, enabling real-time natural language processing and dynamic dialogue generation.  
- Frontend: Developed with **Vue 3**, **TypeScript**, and built via **Vite**, providing a responsive and interactive UI.  
The system incorporates a **character trust system** and **location-based state management**, allowing for branching narratives and evolving gameplay scenarios.  

The architecture supports **human-in-the-loop interactions**, where players' decisions influence the narrative path, and the system provides contextual responses based on these inputs.  

---

## 🛠️ How toUse  
### Installation & Setup  
1. **Clone the Repository**  
   ```bash
   git clone https:/ /github.com/M PX02/ StorytelingAgent.git  
   cd StorytlingAgent  
   ```

2. **Set Up Virtual Environment**  
    ```bash  
    conda create - n story_agent pytho n=3 .9  
    cond a activate story_ agent  
    ```

3. **Backend Setup**  
     ```bash   
     cd backend  
     pip install - r requirements.txt  
     cp .env.exam ple .env  
     ```
     Edit `.env`:  
     `OPENAI_ API_KEY = your_openai_ api_key`  
     etc.  

4. **Frontend Setup**    
     ``` bash  
     cd sharp-school  
     npm install  
     copy .env.exa mple .env.loc al  
     ```

     Edit`.env.local`:  
      `VITE_ API_BASE_URL = http://local host:8 00 0`  

5. **Run Services**  
      - **Backend**:  
        ```bash 
        uvicorn app.m ain:app - reload - port 8  0  8  
        ```
      - Frontend:
        ``` bash
        npm run dev  
        ```

6. **Access Game**  
       Visit [http://localhost :51 73](http:// localhost:5 17 3) in your browser.  

--- 

## 📘 Citation  
No citation information was provided in the repository.  

Note: This repository appears to be a personal or team project rather than an academic publication.