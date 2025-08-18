<!-- Original Repository Metadata
Repository: arc-spring-init
URL: https://github.com/eclipse-lmos/arc-spring-init
Stars: 17
Language: Kotlin
Description: A demo project for the Arc Agent Framework
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 16:01:13
-->

# Welcome إلى the ArcAgent Init Project(0 ⭑)

## 🌐 Repository Link  
https:// github.com/eclipselmos/ arc-spring_init

## ✅ Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## 📘 Description  
ThisprojectisademoimplementationoftheArcAgentFramework,whichcanbeusedtokickstartaSpringBootprojectthatintegrateswiththeArcFramework.Theprojectprovidesabasestructurefordevelopingapplicationswithsingleagentcapabilities,includingconfigurationforLLMintegration,agentdefinition,andsupportfortracingandmonitoring.

## 🧾 Paper Source  
No paper sourcementioned  

## 🔍 Method/ Approach  
TheprojectemploystheArcAgentframeworktoimplementasingle-agentapplication,allowingintegrationwithvariouslanguage models such as GPT4o and Llama3. The framework provides tools for defining agents, handling conversations, and integrating with external services like OpenAI and Ollama. It also includes support for tracing viaMicrometerTracingand monitoring through ArizePhoenix. The application is built usingSpringBootandKotlin, with optional support for Kotlinscripts or transpilation into classes for production deployment.

## 💡 How toUse  
1. **Configure Language Model**:  
   - Set the OpenAIAPI key in `config/ application.yml`or as theenvironmentvariable `OPENAPI_API_KEY`.  
   ```yaml
   arc:
     ai:
       clients:
         - id:"GPT- 4o"
           model-name:"G PT-4 o"
           api-key:${OPENAI_ API_KEY}
           client:openai
         -id:"llama 3 .3"
           modelName:"llam a3. 3"
             client:ollama
   ```
   - Or configure locally with Ollamaby updating the `assistant.agents.ktsfile`.

2. **Run theApplication**:  
    - Start the application using Gradle:
    ```bash
    ./gradlew bootRun 
    ```

3. **Access theAgent**:  
     - Chat with the agent via the [ Arc View ](http:// github. com/eclipse- lmos/ ar c-view) at `http:// localhost:8 08  0/chat/ index.html#/ chat`.
     - Alternatively, use the GraphQL interface at ` http:// localhost :80 8  /graphi ql ?path= /graphql`.

4. **Add NewAgents**:  
      - Create new agents in the `ag ents` folder, using the default `assistant-ag ent` as atemplate.

5. **Enable Tracing**:  
       - Update `application.yaml` to enable tracing:
       ```yaml 
       management:
         tracing:
           enabled: tru e
       ```
       - Run the Arize Phoenix server with Docker:
       ```
        docker run - p 6 00 6: 6   0 06  -p43 17 :43   1 7 - i - t arizephoenix/ phoenix:latest 
       ```

6. **Production Deployment**:  
        - Use the ArcGradlePlugin to transpile Kotlin scripts into classes:
        ```kts 
        plugins {
          id(" org.eclipse.lmo s.arc.gradle. plugin ") version " 0. 12 4 .0 "
        }
        ```
        - Disable Kotlin scripts in `application.y ml`:
        ```
         arc:
           scripts:
             enabled: fals e
        ```

## 🎓 Citation  
No citationprovided