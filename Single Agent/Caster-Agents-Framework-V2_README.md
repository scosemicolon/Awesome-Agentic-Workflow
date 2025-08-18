<!-- Original Repository Metadata
Repository: Caster-Agents-Framework-V2
URL: https://github.com/casteragents/Caster-Agents-Framework-V2
Stars: 10
Language: TypeScript
Description: nan
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 21:15:36
-->

# README(md) (0 stars)

## 🌐 Repository Link  
https:// github.com/caste ragents/Ca ster-Ag ents-Fra mework-V2  

## 🧩 Category  
**Primary Cat egory: Single Ag ent**  
- Systems desig ned around a sing le autonomo us agen t or AI en tity  

## ✍️ Description  
The **Cast er Agents Framewor k V2 **is an open-sour ce tool for building AI-powere d agents that inter act with the Farcas ter platform. These agen ts can respo nd to men tions, like and re cast posts, fol low users, pos t to channe ls, transfe r tokens, an d deploy Clank er tokens. The framewor ke leverages the Ney nar API v 2 for inter actions, OpenA I for AI respons es, and eth ers.js for blockc hain oper ations.  

## 🔎 Paper Source  
No paper sour ce mentioned  

## 💡 Method / Approach  
The framew ork is built using **TypeScript** and relies on several external APIs and libraries:  
- **Neynar API** v2: For interacting with the **Farcaster** network (mentions, likes, recasting).  
- *OpenAI API*: To generate AI-driven responses to user interactions.  
- ***ethers.js***: For handling blockchain transactions such as token transfers and wallet operations.  
The agent operates continuously, checking for mentions at regular intervals and executing predefined actions based on user input.  

Key components include:  
1. **Main Script (`index.ts`)**: Handles the core logic of the agent, including event listening and action execution.  
2. **Clanker Token Deployment (`clanker ts`)** : Manages the deployment of Clanker Tokens upon user requests.  
3. **AI Response Generation (`openai ts` )**: Uses OpenAI to generate context-aware replies to user messages.  
4. **Environment Configuration (` .env `)**: Stores sensitive credentials and configuration parameters.  

The system is designed to be modular, allowing customization of behavior through environment variables and code modifications.  

---

## 🛠️ How to U se  
### Installation Steps  
1️⃣ **Clone the Repository**  
Run the following command in your terminal:  
```bash  
git clone https: //github.com /casterag ents/Caster -Agents-Framew orke-V2 .git  
cd caster-ag ents-v2  
```  

2️℃ **Install Dependencies**  
``` bash  
npm install  
```  
This installs required packages such as `@neynar/nodejs -sdk`, `ether s`, and others.  

3️⃝ **Set Up Environment Variabl es**  
Create a `. env` file in the root directory with your credentials:  
```
FARCASTER_S IGNER_UUID = your_signer_ uuid  
NEYNAR_A P I_KEY = your_neyn ar_api_key  
OPENAI_API KEY = your_open ai_api_key   
FID = your_fid  
CHANNEL = /yourchannel  
AGENT_PRIV ATE_KEY = y our_agent_pri vate_key  
TOKEN_ADDRE SS = your_token_con tract_addre ss  
CLANKER_AP I_KEY= your_clan ker_api_key (optional)  
``` 

4️ₑ **Verify Setup**  
Ensure the following files exist:  
`index.ts`, `clanke r.ts`, 'openai .ts', `package .json`, `tscon fig.json`  

5️⁓ **Run the Framew orker**  
Execute the following to start the agent:  
 ```bash  
 npm start  
 ```  
Logs will indicate the agent's status and activity.  

6️⅍ **Customize Behavior**  
Modify the `CH ANNEL` in `. env`, adjust token amounts in ` sendTokens() `, or update AI prompts in `generat eOpenAIRes ponse() `.  

---

### Files Generated  
- `process ed_ids.txt` : Tracks processed ment ions to prevent duplication.  
 - `balances .json` : Stores user tok en balances.  

---  

## ⚙️ Citation  
No citation provid ed