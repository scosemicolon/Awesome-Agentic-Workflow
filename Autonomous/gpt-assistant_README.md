<!-- Original Repository Metadata
Repository: gpt-assistant
URL: https://github.com/BuilderIO/gpt-assistant
Stars: 523
Language: TypeScript
Description: An experiment to give an autonomous GPT agent access to a browser and have it accomplish tasks
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-07-31 22:12:14
-->

# GTP Assistant (1 ⭐)  

## 🔊 Repository Link  
https:// github.com/ BuilderIO/ gpt- assistant  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Autonomous systems capableof independentoperation  
- ** Evidence**: Foundkeywords: autonomous  

## ✍️ Description  
This project explores creating an autonomousGPT agent that can interact with a browser to perform tasks. The agent uses Qwik for fast web application rendering and Puppeteer for browser automation. It demonstrates how such an agent could execute commands like navigating to specific pages or performing bookings, showcasing its ability to operate independently without human intervention.  

## 💡 Paper Source  
No paper sourcementioned  

## ⚙️ Method/ Approach  
The project leverages the following technologies and methodologies:  
- Uses **Qwik**, a fast framework for building web applications, to create the user interface.  
- Employs **Puppetter**, a Node.js library for controlling headless browsers, to enable the GPT assistant to interact with web pages autonomously.  
-The system integrates with **OpenAI's GPT models**, particularly GPT4, allowing the agent to process natural language prompts and take actions accordingly.  
-A **PostgreSQL database** is utilized to store data related to the assistant’s operations, managed via Prisma for schema migrations and data modeling.  

The overall approach involves combining LLM capabilities with browser automation to create a self-operating task execution system.  

 ## 🛠️ How toUse  
### Installation & Setup  
1. **Clone the repository:**  
   ```bash
   git clone https:/ /github.com/Bui lderIO/gtp-assistant.gi t
   cd gtp-assistent
   ```

2. **Install dependencies:**  
    ```bash  
    npm install  
    ```

3. **Set up environment variables:**  
     - Copy the template file:  
        ```bash   
        cp .env.tem p late .env  
        ```
     - Add your **OpenAPI key** to the`.env`file:  
         ```bash    
         OPENAI KEY=sk -...  
         ```
     -
     - Set up a **Postgresdatabase URL** in the same file:   
         ``` bash  
         DATABASE_URL = postgres://user :password @host: port /database  
         ```

4. **Generate database tables:**  
      ```bash 
      npx pr is ma mig rate dev -- name init  
      ```

5. **Run the development server:**  
       ```bash     
       npm run dev  
       ```

### Usage  
Once running, users can input prompts into the assistant interface, which will then use GPT to interpret the command and execute it through Puppeteer, interacting with webpages autonomously.

## 📘 Citation  
No citationprovided  

---  
*Note: This summary was generated based on the provided README content and metadata.*