<!-- Original Repository Metadata
Repository: embabel-agent
URL: https://github.com/embabel/embabel-agent
Stars: 2314
Language: Kotlin
Description: Agent framework for the JVM. Pronounced Em-BAY-bel /ɛmˈbeɪbəl/
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 19:59:59
-->

# EmbABEL Agent Framework (- ⭐)  

## 🔖 Repository Link  
https:// github.com/ embabel / embabel -agent  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
EmbABEL is aframeworkforauthoringagenticflowsontheJVMthatseamlesslymixesLLM-promptedinteractionswithcodeanddomainmodels.Supportsintelligentpathfindingtowardsgoals.WritteninKotlinbutoffersanaturalusagefromJava.FromthecreatorofSpring.  

TheREADMEincludesanimageof"MeisterderWeltenchronick00",whichappeartobeavisualrepresentationoftheconceptsoftheframework,thoughitsdirectrelevanceisnotexplicitlyexplained.  

## 💡 Paper Source  
No papersourcementioned  

## ⚙️ Method/ Approach  
EmbBEL employs a sophisticated planning mechanism that goes beyond traditional finite state machines or sequential executions. It introduces a true **planning step**, utilizing a **non-LLMAIalgorithm** to dynamically formulate plans. These plans are continuously updated after eachaction, enabling the systemtoadapttonewinformationandobserves theeffects ofpreviousactions.  

Key components include:  
- **Action**: Steps taken by the agent.  
- *Goal*: Target the agent aims to achieve.  
*Condition*: Criteria assessed before executing actions or determining goal achievement.  
-DomainModel: Objects underlying the flow, influencing actions, goals, and conditions.  
-P lan: Dynamically generated sequences of actions toward achieving a goal, incorporating an OODA loop (Observe, Orient, Decide, Act).  

The framework supports **dynamic replanning**, allowing agents to combine known steps in novel orders and make runtime decisions aboutparallelization.  

It leverages **Kotlin** as its primary language but provides a Java-friendly API. The system integrates with **Spring**, **Spring Boot**, and **Apache TomCat**, making it suitable for enterprise applications.  

Additionally, it uses **LLMs like ChatGPT** for prompting and interaction, while relying on **data flow definitions** to infer conditions automatically.  

### Technical Stack  
- Programming Languages: Kotlin, Java  
- Frameworks: Spring, Spring Boot  
- Build Tool: Apache Maven  
- Testing: JUnit5  
- CI/CD: GitHub Actions, SonarCloud  
- Containerization: Docker  
- Templating: Jinja  
- License: Apache 2.  

---

## 🛠️ How toUse  
To use EmbABEL, follow these steps:  

### Prerequisites  
Ensure you have the following installed:  
1. JDK 17+  
2. Maven  
3. IntelliJ IDEA or another IDE supporting Kotlin  
4. Docker (optional for containerized deployment)  

### Installation & Setup  
1.Clone the repository:  
```bash
git clone https:// github .com / embable / embabell -agent
cd embabel-agent  
```

2.Build the project using Maven:  
```
mvn clean install
```

3.Run the application:  
For local development:  
`mvn spring-boot:run`  

For production deployment:  
Use Docker:  
 ```bash
docker build -t embabel-agents .
docker run -p 8080:80 embabel- agents
 ```

### Usage Examples  
1.Create a domain model class representing the objects involved in the agent's workflow.  
2.Define actions, conditions, and goals within the framework.  
3.Configure the planner to generate dynamic plans based on the defined logic.  
4.Deploy and monitor the agent’s performance via the REST API or integrated tools.  

For more details, refer to the `README.md` and the example projects in the repository.  

---  

## ❓ Citation  
No citationprovided