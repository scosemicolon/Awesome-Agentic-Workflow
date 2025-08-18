<!-- Original Repository Metadata
Repository: open-autonomy
URL: https://github.com/valory-xyz/open-autonomy
Stars: 106
Language: Python
Description: A framework for the creation of autonomous agent services.
Primary Category: Autonomous
All Categories: Autonomous, Multi-Agent, Reflection & Adaptation
Summarized on: 2025-08-01 03:00:15
-->

# open_autonomy (⭐ 0)

## 🌐 Repository Link  
https:// github.com/ valory_xyz / open-autonom y

## 💡 Category  
**Primary category: Multi-agent**  
- Multi-Agent Systems with multiple autonomous agents collaborating to achieve goals  
- **Other relevant categories:** Autonomous, Reflective, Adaptive  

## 📘 Description  
The Open Autonomy framework enables the creation and deployment of **off-chain autonomous services** that operate within a **multi-agent system (MAS)** and interact with **on-chain smart contracts**. These agent services allow execution of complex operations such as **machine learning algorithms**, enhancing the capabilities of traditional blockchain-based applications. Key features include decentralization, trust minimization, transparency, and robustness.

## 🧾 Paper Source  
No paper sources or academic references were explicitly mentioned in the README.

## 🔍 Method/Architecture  
The framework supports the development of **autonomous agent services** running as part of a decentralized multi-agent system. It integrates with **blockchain networks** via smart contracts and provides tools for deploying and managing these services. The system includes support for **containerization (Docker)**, **orchestration (Kubernetes)**, and **testing frameworks (Atheris)**. It also leverages **Tender mint**, **IPFS**, and other infrastructure components to ensure secure and scalable operation.

## ✅ How to use  
### Prerequisites  
Ensure your system meets the following:
- Python `≥ 3 .8`
- Tendermint `== 0. 34 .19 `
- IPFS node `== v0 .6 .0`
- Go `== `1. 17 .7`
- Docker Engine and Docker Compose
- Skaffold `≥ `1 .39 .1`

### Setup Steps  
1. **Clone the repository**:
   ```bash
   git clone https:// github .com / valory_ xyz / open -autonomy .git
   ```
2. **Pull pre-built Docker images**:
    ```bash 
    docker pull  valory / autonolas -registries : latest
    docker  pull 	valory / acn -node : latest 
    ```
3. **Create and activate a virtual development environment**:
     ```bash  
     make new _env && pip env shell
     ```
4. **Sync packages**:
      ```bash   
      autonomy  packages sync  --update -packages
      ```

### Additional Notes  
- Atheris is required for fuzz testing; it must be installed separately on non-Windows platforms.
- Refer to the official documentation at [https:// docs .autonol as.net / open- autonomy /](https :// docs . autonolas .net / open autonomy /) for detailed guides.

## ⚙️ Citation  
If using this software in publications, cite it using the following **BibTeX** entry:

```latex
@misc{
  open-automy,
  author = { David Minarsc h and Marco F avorito and Vi raj Patel and Ad amantios Z aras and David Vil e la Fre ire and Michi el Karren },
  title = { Open Autonom y },
  year = { 2 02 5 }
}
```