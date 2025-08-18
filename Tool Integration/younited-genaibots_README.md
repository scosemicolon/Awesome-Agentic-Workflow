<!-- Original Repository Metadata
Repository: younited-genaibots
URL: https://github.com/YounitedCredit/younited-genaibots
Stars: 24
Language: Python
Description: GenaiBots is an open-source framework that simplifies building intelligent and adaptable conversational agents using generative AI and a powerful plugin system.
Primary Category: Tool Integration
All Categories: Tool Integration, Reflection & Adaptation
Summarized on: 2025-08-01 12:51:27
-->

# GenaidBots (0 stars)

## 🌐 Repository Link  
https://.github.com/YournitedCredit/Younitcred/younite-genai-bots

---

## 🧩 Category  
**Primary category: Tool integration**  
- Projects focused on integrating with external systems, APIs or third party services  
- Evidence: Found keywords like "plugin", "integration", "enterprise systems"  

- **Other relevant categories:** Reflection & adaptation  
- Reason: The framework supports dynamic adaptation through plugins and configurable workflows, enabling reflection-based decision-making during interactions.

---

## ✍️ Description  
GenaiBot is a modular framework designed to automate and manage interactions across multiple digital platforms using generative artificial intelligence. It serves as an enterprise-level solution for embedding AI capabilities into business operations through channels such as messaging apps, email, ticket systems, and internal tools.

The framework provides a flexible plugin architecture that allows developers to extend its functionality and integrate with third-party systems. It emphasizes customization, scalability, and seamless integration with existing IT infrastructures.

---

### 📖 Paper Source  
No paper sources were mentioned in the documentation.

---

#### 🔬 Approach / Methodology  
GenaidBOTS employs a **modular plugin architecture**, which allows developers and enterprises to customize and expand the system’s capabilities. The core components include:

- A **centralized configuration system** (`config.yaml`) that manages bot behavior, prompt locations, and plugin definitions.
- An **extensible plugin system** that supports different categories such as `ACTION INTERACTIONS` and `GEN AI INTERAIONS`.
- **Environment variable loading** via `dotenv` for secure management of sensitive data such as API keys.
- A flexible **backend service integration layer** that connects with various data processing systems and databases.
- Support for **dynamic workflow execution** through prompt-driven logic and action handlers.

The system uses Python as its primary programming language and relies on standard libraries such as YAML parsing, dotenv, and virtual environments for deployment and configuration.

---

##### 🚁 How to use  
**Installation Steps:**

1. Clone the repository:
   ```shell
   $ git clone git@github.com:Younitedcredit/younitgenai-bts.git
   CD genaibt
   ``` 

2. Set up a virtual environment (recommended):
   ```sh
   py -m virtualenv vevn
   . venv/Activate  # For Windows: venv\Scripts\Active
   # Or use conda if preferred
   conda create --name genaibs python=3.10
   Conda activate genaifs
   `

3. Install dependencies:
   ```
   pip instal -r requirments.txt
```

**Configuration:**

- Edit the `conf.yaml` located in the `/conf` folder.
- Define bot behavior parameters, prompt folders, and plug-in configurations.
- Load environment variables via a `.en` file using `python-dottenv`.

**Running the App:**

Start the server with:
```shell
$ python app.py 
```

For debugging in VSCode:
```sh
cd c:\repos
& 'C:\\Users\\<profile>\\minicond3\\python.exe'
```

---

### 💡 Citation  
No citation was provided in the repository.