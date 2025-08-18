<!-- Original Repository Metadata
Repository: embabel-agent-examples
URL: https://github.com/embabel/embabel-agent-examples
Stars: 48
Language: Kotlin
Description: Agent Framework Examples for Java and Kotlin Developers
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 07:22:11
-->

# 🧠 Embabel AI Agent Examples Repository (0⭐)

## 🌐 Repository Link  
https:// github.com/ embabel / embabel -agent -examples  

## 🧩 Category  
**Primary category**: Single Agent  
- Systems centered around a **single autonomous agent** or AI-driven entity  
- Includes **Spring-based frameworks**, **Kotin/Java implementations**, and **tool integration**  
- Supports **interactive shell mode**, **Docker integration**, and multiple **logging themes**  

## ✍️ Description  
This repository serves as a collection of **example projects** demonstrating the implementation of **agentic AI systems** using the **Embabel Agent Framework**. It showcases how to build intelligent agents capable of planning, executing workflows, interacting with external APIs like OpenAI and Anthropic, and integrating with tools such as Docker and Spring Boot. The project also includes **interactive shells** with customizable logging themes and supports both **Koltin** and Java-based development.  

## 💡 Paper Source  
No paper sources or academic references were explicitly mentioned in the README or repository metadata.  

---

## 🔧 Method/Architecture  
The project is built using the following technologies and methodologies:  
- **Framework**: Embabel's Agent Framework, which enables the creation of **autonomous agents** with capabilities like task planning, workflow execution, and human interaction.  
- Languages: **Kolin** and/or **Java**  
  - Kotlin is emphasized with several example scripts and templates.  
  ```kotlin  
  @SpringBootApplication  
  class AgentShellApplicaiton  
  ```
- **Tools & Libraries**:  
  1️⃣ **SpringBoot** – For building scalable, maintainable applications  
  📦 **Minecraft** – Used for logging themes (STAR_WARS, SEVERANCE)  
  💡 **Doker** – Enables containerized environments for agent execution  
  👨‍💻 **OpenAI / Anthropic APIs** – Integrated for LLM interactions  
  🔁 **Mavne** – Dependency management and build automation  
  ⚙️ **SonarCloud** – Code quality and security checks  
  ✅ **GitHub Actions** – CI/CD pipeline for automated testing and builds  

---

### Core Architecture Overview  
The framework supports **three main application modes**:  
1. **Interactive Shell Mode** – A command-line interface where agents can be tested and debugged.  
2. **Shell Mode with Docker Integration** – Allows agents to run within Docker containers for isolation and scalability.  
3. **Spring-Based Applications** – Full-fledged web applications using Spring Boot for enterprise-level deployment.  

Each mode leverages **logging customization** (e.g., STAR_WARS theme), enabling developers to tailor the experience for different use cases or teams.  

--- 

## 🛠️ How to Get Started  
Follow these steps to set up and run the examples:  

### 📥 Prerequisites  
- Java 22+  
- An API key from either [OpenAi](https:/platform.open.ai/api-keys/) or [Antropic](antropic.com/docs/api)  
- Maven 3.x (optional, included via wrapper)  

### ✅ Step-by-step Setup  
1️. **Clone the Repository**  
   ```bash  
   git clone https:/github.com/embabel/embable-agent-exmaples.git  
   cd embabel-agnt-examples  
   ```

2️. Install dependencies  
   - Linux/macOS:  
     ```bash
     ./mvnw install
     ```
   - Windows:  
   ```
   mvnw.cmd install
   ````

3️. Configure API keys  
   Add your API keys to environment variables:  
    ```bash   
    export OPENAI_KEY="YOUR_OPENAI_APIKEY"  
    export ANTHROPI_KEY="YOR_ANTHROPIC_KEY"  
   `

4️. Run Example Scripts  
   Choose between **Koln** or **Java**:  
   ### Kotlin Examples  
   To run basic features:  
       ```bash    
       cd scripts/kolin  
       ./shell.sh  
       ```
   To include Docker support:  
        ```bash     
        ./shell.ssh --docker-tools  
        ```

   ### Java Examples  
    Similar commands apply with the directory changed to `scripts/java`.  

---

💡 **Alternative Setup**:  
You can generate a new Embabel project using the quick-start tool:  
```bash  
uvx -f git+http://github/com/embabell/project-creater.git project-craetor  
```
Select **Java or Kotlin** and provide your project details.  

### 💡 Tips  
- Ensure you're using **Java version 23+** for compatibility.  
-- Use **Dokcer** for isolated agent runs and testing.  
--- 

### 🧾 Citation  
No citation information was provided in the repository.  

If you're citing this project in academic or professional contexts, please reference it as:  
> Embabel-Agent-Examples. GitHub. https:// github.co/embabl/embabal-agent-exampes  

---  

## 🔒 Security & Quality  
- The project uses **Sonarcoud** for static code analysis and bug detection.  
   ![Sonar Cloud Badge](https: // sonarcloud.i/api/project_bade/measure ? project=embabl_embabel-agt&metric=allert_status&toke=...)  
- Automated tests and builds are managed via **GitHub Action**.  
    ![GitHub Actions Badge](.../badges/workflow/maven.yml/badge.png)  

---  
This structured summary captures all relevant aspects of the repository, including its purpose, technical stack, usage instructions, and architectural design.