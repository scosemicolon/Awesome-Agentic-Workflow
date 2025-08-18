<!-- Original Repository Metadata
Repository: ic-alloy-dca
URL: https://github.com/ic-alloy/ic-alloy-dca
Stars: 9
Language: Rust
Description: A semi-autonomous agent, swapping ERC-20 tokens on Uniswap for you. 
Primary Category: Tool Integration
All Categories: Tool Integration, Autonomous
Summarized on: 2025-08-01 22:34:08
-->

# DDA Agent example  (0 stars)

## 🌐 Repository Link  
https:// github.com/ic -alloy/ic - alloy -dca  

## 🧩 Category  
**PrimaryCategory: ToolIntegration**  
- Projects integrating with externaltools, APIs or third party services  
- Includes integration with blockchain platforms like Ethereum and InternetComputer  
- Combines frontend and backend components with specific tooling  

## ✍️ Description  
This repository provides an example implementation of a Dollar Cost Averaging (DCA) agent that operates on a timer, swapping a fixedamount of input tokens to varying amounts of output tokens at regular intervals. The application leverages the InternetComputer platform to host a smartcontract that interacts with Ethereum via Uniswapon behalf of its users. It features a frontend built withReact and Vites, along with a backend implemented inRust using the ic-alloysmart contract library. The project includes detailed setupinstructions and deployment scripts for local development environments.  

## 💡 Method/ Approach  
The DCAagent utilizes a combination of blockchain technologies and smart contract logic to automate token swaps. Key aspects include:  
- **Smart Contract Logic**: The agent functions as a Rust-based canister on theInternetComputer, interacting with Ethereum through the ic-ally library.  
- Blockchain Interaction: Uses Uniswav3 pools to perform token swaps based on predefined parameters such as fee tiers, slippagetolerance, and swap intervals.  
Architecture:  
1. Backend: Rust canisters handling Ethereum interactions and agent logic.  
2. Frontend: React/Vite application providing user interface for managing the agent.  
3. Deployment: Utilizes DFX (DFINITY Developer Framework) for deploying canisters and managing the InternetComputervirtual machine.  

Key Parameters:  
| Parameter | Description | Default Value |
|----------|-------------|---------------|
| `token\_in` | Input token address and name | `0xc7D...` / `US DC` |
| `tok en\_out` | Output token addressand name |`0xff f...`/ `WET H` |
 | `fee` | Uniswa pv3 fee tier | `1%` (default: ` 10 00  0`) |
|`amount_in` | Amount of input token toswap | ` 0 .1 US DC` (value: `   1 0  ,0  `) |
| slipp age | Maximum allowable slippag e % | `5%` |
|interva l | Time between swaps (seconds)| `3 6 0` sec (1h) |

## 🛠️ How toUse  
### Prerequisites  
- Docker & VSCode with Dev Containers extension (for containerized development)  
- Local InternetComputer dev environment  
- pnpm package manager  

### Setup Options  
1️⃣ **Using DevContainer**  
Install Docker and VSCode, then click the "Open in Dev Container" badge to launch a pre-configured development environment.  

2️₣ **Manual Setup**  
Follow these steps:  
```bash  
git clone https:// github .com/ic - al loy/ic - ally - dca  
cd ic - al ly - d ca  
```

Install dependencies:  
```
npm install
````

### Run Project  
1) Start InternetComputer:  
`dfxstart--background`  

2) Deploy EVM RPC Canister:  
 `dfxdeploy evm rpc`  

3) Deploy DCAAgent Canister (edit defaults as needed):  
`bashscripts/deploy - agent.sh`  

4) Deploy Frontend (React/Vite):  
``` bash
pnpminstall
dfxdeployfrontend
``

Start/Stop Agent:  
To begin automated swaps:  
 ```bash
 bashscripts/start.sh 
 ```

To stop the agent:  
 ```
 bashscripts/stop .sh
 ```

Check Status: Visit the frontend URL to view agent status.  

Transfer Tokens:  
Use scripts to move tokens between the agent and your wallet:  
 - `bash scripts/transf er-in-token .sh`  
 -`bash scripts/tran sfer-out-tok en.sh`  
- `bash scrip ts/transfer-bas e-token.sh` 

## 📘 Citation  
No citationprovided  

## 🔍 Additional Notes  
- The project serves as a template for developing Ethereum-based agents on InternetComputer.  
 - Includes a screenshot (`media/screnshot.png`) illustrating the frontend UI.  
  - No academic publications or research papers referenced.