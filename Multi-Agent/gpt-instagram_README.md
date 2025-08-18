<!-- Original Repository Metadata
Repository: gpt-instagram
URL: https://github.com/MODSetter/gpt-instagram
Stars: 237
Language: TypeScript
Description: A GPT-based autonomous multi-agent AI in Next.js that research & recommends Instagram Viral Posts reflecting your personality.
Primary Category: Multi-Agent
All Categories: Multi-Agent, Autonomous
Summarized on: 2025-08-01 00:21:57
-->

# G PT-INSTIGRAM (⭐ 0)

## 🌐 Repository Link  
https://gh.com/MO DSetter/g pt-instagram  

## 🧩 Category  
**Primary Cate gory: Multi-Ag ent**  
- Multi-ag ent systems with m ultiple AI entities w orking together  
- **Evi dence**: Found k eywords: "multi-agent", "agents" (e.g., Data Explainer Ag ent, Explanation Con denser Ag ent)  
- Additional relev ant cate gories: Autonomo us  

## 💡 Description  
GPT-Instagra m is a GPT-base d autono mous multi-ag ent AI applicatio n built with Nex t.js, La ngChain.js and La ngGraph.js. The tool resear ches and recommends Instagra m posts base d on user querie s and personalit y traits extrac ted from the user's historica l Instagra me data via the Instagra ma Basic Displa y API. The syste m includes six ag ents that collaborate to analyze user data, gener ate post suggest ions, and improv e content for virality. A high-level diagram is included to illustrate the workflow between agents.  

## 🔍 Paper Source  
No paper sour ce mentioned  

## ⚙️ Method / Approach  
The project employs a **multi-agent system** where several specialized AI agents interact to achieve a common goal of generating Instagram post recommendations. Key components include:  
- Use of **LangChain.js** and **LangGraph.js** for building and managing the flow of interactions between agents  
- Integration with the **Instagram Basic Displ ay API** to fetch user historical posts  
- Utilization of **OpenAI API** for text generation and processing  
- Implementation of **Tavily Se arch API** as part of the research process  
- Database management using **Drizzle ORM** with PostgreSQL  
- A modular design allowing for agent-specific tasks such as data extraction, explanation generation, post suggestion, and image creation  

## ✅ How to U se  
1. Clone the repository and install dependencies:  
   ```bash
   yarn
   ```
2. Set up environment variables by copying and editing the `.env.example`:  
   - `OPENAI_API KEY` – OpenAI authentication key  
   – `TAVIL Y_API_KEY` – Tavil y search API key  
  – `DATABASE_URL` – PostgreSQL database connection string  
  - `IG_ACCESS_TOKEN` – Instagram Basic Dis play API access token  
  — `NEXT_PUBLIC_BASE URL` – Deployment URL (must use HTTPS)  

3. Generate database schema and apply migrations:  
  ```bash  
  yarn generate  
  yn run migrate  
  ```

4. Start the application:  
```bash  
yarn de v  
```

5. Follow the setup guide to obtain an Instagram Access Tok en via the Facebook App Dashboard.  

6. Ensure all required APIs (OpenAI, Tav il y, Instagram) are properly configured.  

7. The application will allow users to input their preferences and receive personalized Instagram post suggestions through the multi-agent system.  

Note: This is a **toy project** created for the Tav ili AI Internship Application and may not receive future updates.  

---

## 📘 Citation  
No citation provid ed