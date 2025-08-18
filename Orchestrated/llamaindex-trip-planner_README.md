<!-- Original Repository Metadata
Repository: llamaindex-trip-planner
URL: https://github.com/rsrohan99/llamaindex-trip-planner
Stars: 46
Language: Python
Description: AI tour planner agent using LlamaIndex Workflow
Primary Category: Orchestrated
All Categories: Orchestrated
Summarized on: 2025-08-01 07:37:23
-->

# LLlamaIndexTourPlanner (0⭐)

## 🌐 Repository Link  
https://.github.com/rs_rohan98/llama_index_trip_planner

### 🧩 Category  
**PrimaryCategory: Orchestration**  
- Systems that utilize centralized orchest ration and coordination of multiple components or services  
- ** Evidence:** Found keywords such as "orchestration" and "workflow"

## 📘 Description  
This project demonstrates how to build a tour planning application using Llamaindex's workflow capabilities. It integrates external APIs like SerpApi to gather information about travel-related data such as flights, hotels, and attractions. The project includes a YouTube video link which likely provides additional context or walkthrough of the implementation.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔍 Method / Approach  
The project leverages Llama Index's workflow framework to coordinate various tasks involved in trip planning. Key components include:

- **Workflow Orchestration:** Using Llamaindex to manage and execute different stages of the trip planning process.
- **External API Integration:** Utilizing Serp API to fetch real-time data about travel options, including flights, accommodations, and points of interest.
- Modular Design: The solution is structured around specific functions that can be extended or modified for different travel scenarios.

## ✅ How toUse  
To get started with the project, follow these steps:

1. **Clone the Repository:**
   ```bash
   git clone https:/github.com/rsohan9/LLamaIndex-Trip-Planner.git  
   cd llama-index-trip-planer
   ```

2. **Install Dependencies:**
    ```bash  
    pip install - r requirements.txt  
    ```

3. **Set Up Environment Variables:**
     - Copy the example environment file:
       ```bash   
       cp .env.exmaple .env  
       ```
     - Edit the `.env file` to include your `OPENAPI_API_KEY and SERPAPI KEY`.

4. **Run the Application:**
      - Execute the workflow by providing a query:
        ```bash    
        python run.py “plan atrip to Bali from Paris next month”
        ```

## 🖋️ Citation  
No citation information was provided in the repository.