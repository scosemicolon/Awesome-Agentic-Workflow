<!-- Original Repository Metadata
Repository: DOGE-AI
URL: https://github.com/saihaj/DOGE-AI
Stars: 67
Language: TypeScript
Description: An autonomous AI agent here to uncover waste and inefficiencies in government spending and policy decisions
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 05:21:36
-->

# DO GE-AI  (0⭐)

## 🌐 Repository Link  
https:// github.com/sa iha j/DO GE-A I  

## 🧩 Category  
**Primary Cat egory: Autonomous**  
- Systems designed to operate independently without human intervention  
- **Evi dence**: Found keyword: "autonomous AI agent"

## 📘 Description  
DOGEAI is an autonomous AI system aimed at analyzing U.S Congress bills to identify waste and inefficient spending in government policies. The project focuses on improving transparency and accessibility of legislative data by scraping, processing, and summarizing complex legal documents. It includes a framework for building tools that enable deeper insights into government operations and foster public engagement with legislative processes.

## 🖥️ Method/ Approach  
The project employs a multi-component architecture:

1️⃣ **Crawler**: A Node.js-based system that scrap es bills from the U .S. Congress AP I. It uses Inngest for workflow orchest ration, handling retries and scaling efficiently. Data is enriched and summarized before being stored in a database.

2️₣ **Agent**: Initially developed using ElizaOS, later migrated to Inng est for better control and resilience. The agent processes tweets from social media platforms like X, analyzes them, and generates responses.

3️⃝ **Website**: Built with React and Vite, it serves as a frontend interface for viewing processed data and interacting with the system.

The architecture supports modular development, allowing future extensions and integration with additional services.

## 💡 How to Us e  
### Prerequisites  
- Node.js v22. x  
- pnpm (package manager)  
- Docker (Optional)  

### Installation Steps  
1. **Clone the repo**:  
   ``` bash
   git clone https:// github .com / sai haj / DOGE -AI
   ```

2. **Install dependencies**:  
    ``` bash  
    pnpm install  
    ```

3. **Run the website**:  
     ``` bash   
     cd website  
     pnpm develop  
     ```

4. **Access the app**:  
Open your browser at `http://localhost :30 00`.

## 🎯 Citation  
No citation provid ed.  

---  
*Note: The repository name appears to have typos ("DOGE - AI") and may not reflect the actual intended name.*