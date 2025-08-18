<!-- Original Repository Metadata
Repository: uomi-node
URL: https://github.com/Uomi-network/uomi-node
Stars: 8
Language: Rust
Description: Pioneering blockchain network enabling AI agents to operate autonomously through economic agency. Uomi empowers digital entities to deliver real-world value, transact independently, and evolve through market dynamics, creating a new paradigm of AI-driven decentralized intelligence.
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 23:40:26
-->

# install.Substrate.development.environment.via.automatic.script (0⭐)

## 🌐 Repository Link  
https:// github.com/Uom i-network/uom i-node  

## 🧩 Category  
**Primary Categor y: Autonomous**  
- Systems designed to operate independently without human intervention  
- Integration with blockchain and decentralized networks  
- Support for AI agents and economic agency in physical environments  

## ✍️ Description  
The `uomi-node` repository provides the foundational infrastructure for creating autonomous systems that leverage blockchain technology and AI agents to deliver value to users. The project emphasizes the creation of self-sustaining digital entities capable of interacting with the physical world through economic mechanisms. It includes tools for setting up a validator Node, managing dependencies, and integrating with IPFS for data storage and retrieval. A visual representation of the project is included as an image (`uomi.jpeg`) to illustrate its conceptual framework.

## 📘 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository metadata.

## 🔧 Method/ Approach  
The project utilizes **Substrate**, a modular framework for building blockchains, to develop a custom blockchain network tailored for AI-driven applications. Key components include:

- **Node Setup**: Instructions for compiling and running a validator_node using Rust and Cargo, including integration with IPFs for decentralized storage.
- **Dependency Management**: A workspace-based structure with centralized dependency management in the `Cargo.t om l` file, allowing for easy version control across crates.
- Blockchain Features: Implementation of validator functionality, session key rotation, and RPC interactions for node configuration and key management.
- Development Tools: Support for local testing with `foreman`, and integration with pallets for inserting keys into smart contracts.

The architecture supports both standard and no-std environments, making it adaptable for embedded or constrained systems.

## 💡 How to Us e  
### Installation & Setup  
1. Install Substrate:  
   ```bash
   curl https:/ /getsubstrat e.io - sSf \| bash - s -- -- fast
   ```

2. Clone the repository:  
    ```bash  
    git clone –recurse -submodules https:/ github.com/ Uomi -network/ uomi -node .git  
    ```

3. Set up hooks for conventional commits:  
     ```bash   
     sh ./ scripts/ setup -hooks.sh  
     ```

4. Download IPFS clients:  
      ```bash    
      wget https:/ storage.uomi .ai/ ipfs_linux_ amd64  - O ./ client/ ip fs -manager/ src/ ipf s_linux_ am d64  
      wget http s:/ storage. uomi . ai/ ip f s_linux_arm 64   - O . / client/ i pfs -manager / src / ipf slinux_arm6 4  
       wget http :/ / storage. uom i . ai / ipfs_m acOS  -O . / clie nt / ip fs-ma cOS  
      ```

5. Compile the node:  
       ```bash        
       cargo build –release  
       ```

### Running the Node  
Run the node with the following parameters:  
```bash  
./ target/ release/ uo mi \  
-- base -path < path to save bloc ks > \  
– chain < chain name > \   
– name < node display name >  \  
— port 3 03 33 \  
—— rpc -port 9 94 4 \  
- validator  
```

### Key Commands  
- Rotate session key:  
  ```bash     
  curl - H 'Content -Type: applic ation / json' -- data '{ " jsonrpc ":" 2 .0 ", " method ": " author_rotateKeys ", " id ": 1 } ' localhost: 9844  
  ```

- Insert keys into pallets:  
        ```bash       
        curl -  H "Content - Type: applicati on / json" \  
        -d '{"id ":  1 , "jsonr pc ":"  2  .0  ", " meth od ": " auth or_insertKey ", " params ":["ipfs ", "// Alice // stash ", "0x be5ddb 15 79 b72 e84 52 4 fc29 e78 60 9e 3c af42 e 85 aa 11 8 eb fe 0b 0 ad 40 4b 5b dd 25 f "]}' \  
         http: // localhost:   9   84   4
        ```

## 🖋️ Citation  
No citation information was provided in the repository.