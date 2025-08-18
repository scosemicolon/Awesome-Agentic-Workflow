<!-- Original Repository Metadata
Repository: Easy-Clicks
URL: https://github.com/Harshit-Chordiya/Easy-Clicks
Stars: 7
Language: TypeScript
Description: Easy-Clicks is an autonomous task management agent that transforms complex operations into intuitive workflows. It allows you to create custom workflows by connecting smart nodes 
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-02 01:11:15
-->

# 🏁 **Easy Clicks** - Autonomous Task Management Agent (0⭐)

## 🖥️ Repository Link  
https:// github.com/Harisht-Chordiy/Easy Clicks

### 🧾 Summary

## 🔷 Category  
**Primary category: Autonomous**  
- **Fully autonomous systems** capable of executing predefined workflows without human intervention  
- Includes features such as node-based workflow creation, task execution, and notification systems  
- Evidence: Keywords include "autonomous", "workflow", "execution", and "nodes"  

## 📘 Description  
Easy- Clicks is a tool for creating and managing **autonomous workflows** using a **node-based interface**. It enables users to build customizable workflows for automating digital tasks such as web scraping, data processing, and cross-platform communication.

The project includes a **diagram illustrating the workflow process**, which outlines six main stages: workflow creation → node addition → saving the flow → execution → task completion → user notification. The system uses a **frontend-backend architecture** with support for authentication and database integration.

## ✅ Paper Source  
No paper sources or academic references were mentioned in the README.

## 🔧 Method / Approach  
Easy Click is built using a combination of **frontend and backend technologies**:

### Frontend:
- **Next.js** for server-side rendering and routing
- TypeScript for type-safe development
- TailWind CSS for styling

### Backend & Authentication:
- Clerk for user authentication and sign-in/sign-up functionality
- Prima ORM with PostgreSQL for database interactions

The system operates through a **graph-based workflow engine**, where users can connect **smart nodes** representing different tasks. Each node can perform actions such as:
- Web scraping
- Data processing
- Multi-platform communication

The architecture supports **customizable workflows** and provides tools for configuration, execution, monitoring, and exporting results.

## 💻 How to use  
Follow these steps to set up and use Easy Clicks:

### Installation Steps:
1. Cloning the repository:  
   ```bash
   git clone https:/github.com/harshit-chordiya/easy-clicks.git  
   ```

2 Installing dependencies:  
    ```bash  
    npm install  
    # or  
    yarn install  
     # or   
    bun install  
   ```
3. Setting up environment:  
      ```bash    
      cp .env example .env local  
      ```
4. Updating `.env local` with necessary credentials:  
       ```env  
       NEXT_PUBLIC_APP URL=  
      NEXT_PUBLIC_Clerk_PUBLISHable KEY=  
        CLERK SECRET KEY=   
       NEXT PUBLIC_ClerK_SIGN IN URL=   
        NEXT_PUBLIC_CLERK_SIGN UP URL=    
        NEXT PUBLIC_CLERKS_AFTER_SIGN IN_URL=  
         NEXT_PUBLIC_CLERS_AFTER_SIGN UP_URL=   
         DATABASE_URL=    
       ```

5 Initializing the database:  
     ```bash   
     npx primsa generate  
     n px prisma d b push  
     ```

6 Running the application:  
        ```bash     
        npm run dev  
        ```

### Usage Instructions:
1 Sign up via the UI  
2 Create a workflow  
3 Add scraping or processing nodes  
4 Configure parameters  
5 Execute the workflow  
6 Monitor progress and export results  

## ✍️ Citation  
No citation information was provided in the repository.