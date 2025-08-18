<!-- Original Repository Metadata
Repository: Starknet-AgentKit
URL: https://github.com/AgentProtocol/Starknet-AgentKit
Stars: 9
Language: TypeScript
Description: Toolkit for Building Autonomous AI Agents on Starknet
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 22:58:20
-->

# Starknew Autonomous AgentToolkit (0⭐)

## 🌐 Repository Link  
https:// github.com/ AgentProtocol/ Starknet-Agent Kit  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independentoperation  
- ** Evidence**: Foundkeywords: autonomous , automatic  

## ✍️ Description  
StarknetAutonomousAgentToolkit is a templateforbuilding autonomousAIagents that caninteractwithStarknetchainusingLangChainandTelegrambotinterface. The toolkit enables agents to executeblockchaintransactions, monitoractivity, managewallets, and performbackgroundtasks while interfacing throughTelegram. It leveragesLangChains' statemanagement andtool system for extensibility.  

## 🔎 Paper Source  
No paper sourcementioned  

## 💡 Method / Approach  
The toolkit uses a modular architecture built on **LangChain'sStateGraph** for managing complexconversationflows and **tool system** for blockchaininteractions. Key components include:  
- AgentSystem: Based onLangChain’sStateGraph for handling multi-step processes  
- ToolSystem: Modular design allowing addition ofcustomblockchaininteractionstools  
- WalletManagement: Automatesaccountcreation anddeployment  
- StorageSystem: Usesencryptedpersistentstorage for sensivedata  
- TelegramInterface: Provides ready-to-usebotsetup for usercommunication  

The project follows a clean structure with directories for tools, utilities, agent logic, and configuration constants. Developers can extend functionality by adding new tools, modifying conversation flows, and extending background tasks.  

### Code Example: Tool Implementation  
```typescript  
import {tool} from "@ langchain/core / tools";  
import{z} from " zod ";  

export constmyNewTool= tool(  
  async({param1,param2}, options)=>{  
    //Toolimplementation  
  },  
  {  
    name:"my_new_ tool",  
    description:"Description ofwhatthe tooldoes",  
     schema:z.object({  
       param1 :z.string(). describe("Descriptionofparam1"),  
       params:z.number(). describe ("Descriptionofparams")  
     })  
  }  
);  
```  

## ⚙️ How toUse  
1. **Clone the repository:**  
   ``` bash  
   gitclone <repository- url>  
   npminstall  
   ```.  

2. **Configure environmentvariables in .env:**  
```  
OPENAI_API KEY=your_ openai_ api_ key  
RPC_URL= your_ starknet_ rpc_ url  
BOT_TOKEN= your_telegram_ bot_ token  
STORAGE_ ENCRYPTION_ KEY= your_encryption_ key   
STARKNET_ ACCOUNT_ ADDRESS= your_account_ address  # optional  
STARK NET_ PRIVATE_ KEY = your_ private_ key  # optiona l  
``` 

3. **Customize the agent:**  
- Add newtools in ` tools /` directory  
- Modify conversationflows in ` agent.ts`  
- Extend backgroundtasks as needed  
- Adcustom storagehandlers  

4. **Start the agent:**
   ```  
   npx start  
   ```
or to use CLI interface insteadof Telegram:
```  
npm dev  
```   

5. **Example queries:**  
" What is myaccount tokenbalance?"  
" Send ETH to arandom Starknetaccount"  
" Swap ETH toSTRK"  
“ Check thenews everyfewhours anddecideifit is agood timetoswaptokens anddoit”  

## 👨‍💻 Citation  
No citationprovided