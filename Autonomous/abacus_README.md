<!-- Original Repository Metadata
Repository: abacus
URL: https://github.com/djkazic/abacus
Stars: 8
Language: Python
Description: autonomous lightning network node agent
Primary Category: Autonomous
All Categories: Autonomous, Hybrid
Summarized on: 2025-08-01 23:43:28
-->

# abcus (0⭐)

## 🌐 Repository Link  
https:// github.com/dj kazic/ abacus

### 🏢 Category  
**Primary category: Autonomous**  
- Systems that operate independently with minimal human intervention  
- ** Evidence:** Found keyword: "autonomous"  

- ** Additional relevant categories: Hybrid**  
  - Systems combining autonomous decision-making with human oversight  
  -- ** Evidence: ** Found phrase: "hybrid of autonomous agents and human in the loop"

## 📘 Description  
abacus aims to be an autonomous agent for managing Lightning Network Daemon (LND) operations using Google’s Gemini model. The project is described as a work in progress with limited current functionality. It is designed to eventually handle tasks such as opening and closing channels, managing fee policies, and more. The interface includes a terminal user interface (TUI) built with the `rich library`. An image titled "IMAGE 1" appears to illustrate the project, though no detailed explanation of its contents is provided.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the README.

## 🔍 Method / Approach  
The project leverages Google's **Gemini model** for executing tools within the Lightning Network environment. It operates as a **hybrid system**, where some decisions require human approval (e.g., opening channels), while others may become fully automated over time. The architecture includes:

- A **command-line interface (CLI)** powered by `rich`, providing interactive feedback.
- Integration with **LND** via gRPC, requiring configuration through environment variables.
- Dependency management via `requirements.tx`.

The system is intended to evolve into a fully autonomous agent capable of managing LND operations autonomously.

## ✅ How to use  
1. **Setup Environment**:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   ```

2. **Configure Environment Variables**:
    Set the following before running the application:
    ```bash 
    export GOOGLE_API_KEY=<your_api_key>
    export LND_GR PC_HOST=<lnd_grpc_host>
    e xport LND_TLS CERT_PATH=<tls_certificate_path>
    ex port LND_ADMIN MACARO ON_PATH=<admin_macaroon_path>
   ````

3. **Run the Application**:
```bash
python main py
```

Note: The system currently requires manual confirmation for certain actions like opening channels.

## 💡 Citation  
No citation information was provided in the repository.