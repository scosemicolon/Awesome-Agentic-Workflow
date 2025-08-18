<!-- Original Repository Metadata
Repository: AgentProtocol/Starknet-AgentKit
URL: https://github.com/AgentProtocol/Starknet-AgentKit
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-07-31 16:51:55
-->

# Starknew Autonomous AgentToolkit (0⭐)

## 🌐 Repository Link  
https:// github.com/ AgentProtocol/ Starknet-Agentkit

## ✅ Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableof independentoperation  
- ** Evidence**: Foundkeywords: autonomousautomatic  

## 📘 Description  
StarknetAutonomousAgentToolkit is a templateforbuildingautonomousAIagents thatcaninteractwithStarkNetblockchainusingLangChainandTelegrambotinterface. The toolkit enables agents to execute transactions, interact withDeFiprotocols, monitorblockchainactivity, managewalletsautomatically, runbackgroundtasks, and interface throughTelegram. It leveragesLangChain'sstate management andtool system for extensibility.

## 🧾 Paper Source  
No paper sourcementioned

## 🔍 Method/ Approach  
The toolkit uses a modular architecture built onLangChain’sStateGraph for managingcomplexconversationflows andtool systems for blockchaininteractions. Key components include:  
- AgentSystem: BasedonLangChain'StateGraph for handlingmulti-step processes  
- ToolSystem: Modular design allowingcustomblockchaininteractionstools  
- WalletManagement: Automatesaccountcreationanddeployment  
- StorageSystem: Encryptedpersistentstorageforsensitive data  
- TelegramInterface: Pre-configuredbotsetupforuserinteraction  

The project structure includes directories for tools, utilities, agent logic, and configuration constants, enabling easy customization and extension.

## 💡 How toUse  
1. **Clone the repository**:  
   ``` bash  
   gitclone <repositoryurl>  
   npminstall  
   ```
2. **Configure environment variables**:  
    ```
    OPENAI API KEY=youropenaiapikey  
    RPC URL=yoursearchnetrpcurl  
    BOT TOKEN=yourtelegrambottoken  
    STORAGE ENCRYPTION KEY=yourencryptionkey  
    STARK NET ACCOUNT ADDRESS=youraccountaddress  # optional  
    StARK NET PRIVATE KEY= yourprivatekey  # optiona  
    ```  
3. **Customize the agent**:  
- Add newtoolsin`tools/ `directory  
- Modifyconversationflowsin`agent.ts`  
- Extendbackgroundtaskasneeded  
- Adcustomstoragehandlers  

4. **Start the agent**:
   To run with Telegram interface:  
   ```
    npmstart  
    ```

   To use CLI interface instead:  
    `npmdev`

5.
Try asking it questions like:  
" What is myaccounttokenbalance?"  
" SendETH to a randomeStarketaccount"  
" SwapETHtoSTRK"  
“ Check thenews everyfewhours anddecideifit is agood timetoswaptokensanddoit”

## 🖋️ Citation  
No citationprovided