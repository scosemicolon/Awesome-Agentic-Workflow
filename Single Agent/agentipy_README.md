<!-- Original Repository Metadata
Repository: agentipy
URL: https://github.com/niceberginc/agentipy
Stars: 248
Language: Python
Description: The #Python framework for connecting AI agents to any onchain app on  @solana-labs  🤖🐍
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 00:14:51
-->

# Agentipy: YourAI Agent Toolkitfor Blockchain Applications(0 ⭕)

## 🌐 Repository Link  
https://www.github.com/nicberginc/agntipy

### 🧾 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## 📘 Description  
AgentiPYisapythontoolkitdesignedtoempowerAIagentsinteractseamlesslywithblockchainapplications,focusingonSolanaandBase.Itsimplifiesdevelopmentofdecentralizedapplications(dApps)byprovidingtoolsfortokenmanagement,NFThandling,andmore.Withafocusoneaseofuseandpowerfulfunctionality,AgentiPylowersbarriersfordeveloperscreatingrobustandsophisticatedblockchain-basedsolutions,leveragingAI-drivenworkflows.

## 💡 Paper Source  
No paper sourcementioned

## 🔍 Method/ Approach  
AgentipyemploysanextensiblearchitecturethatintegratesAIagentswithblockchainsuchasSolana andBase. The toolkit leverages asynchronous programming paradigms to optimize blockchain interactions, enabling efficient execution of tasks like token trading,NFT management,andDeFi operations. It includes features such as Coingecko integration for real-time market data, Model Context Protocol(MCP)support for standardizedAIinteraction, and extensibility for custom protocol development. The design emphasizes modularity, allowing developers to integrate with existing AI frameworks and blockchain ecosystems.

## ⚙️ How toUse  
### Prerequisites  
- Python 3.x (3.9+ recommended)  
- Solana CLI  
- Langchain (for AI integration)  
```bash
pip installlangchain
```
- Wallet with private keys  
- Optional API keys for external services (e,g.,CoinGecko)

### Installation Steps  
1. Create a virtual environment (recommended):
```bash  
python -mvenv venv  
```
2. Activate the virtual environment:
```bash 
source venv/ bin/ activate (Linux/macOs)  
venv\Scripts \activate (Windows)  
```

3. Install AgentiPY:
``` bash  
pip install agenti py  
````

4. Verify installation:
```python  
import agentipy  
print(agentipy. __version__) # Example Output: 1.0 .0  
``

### Usage Examples  
For example, to fetch token balances:
``` python  
from agentipy.wallet import Wallet  
wallet = Wallet("your_wallet_address")  
balance = wallet.get_balance()  
print(f"Balance: {balance} SOL")  
``  

To perform a token swap using Jupiter protocol:
```py  
from agen tipy.protocols.jupiter import JupiterSwap  
swap = JupiterSwap(wallet, from_token="USDC", to_token="SOL", amount=100)  
tx_signature = swap.execute()  
`` 

## 🧑‍💻 Citation  
No citationprovided