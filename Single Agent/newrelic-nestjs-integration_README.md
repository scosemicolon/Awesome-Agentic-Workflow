<!-- Original Repository Metadata
Repository: newrelic-nestjs-integration
URL: https://github.com/newrelic-experimental/newrelic-nestjs-integration
Stars: 27
Language: TypeScript
Description: Sample dockerized NestJs framework service integration with New Relic Node.js Agent showing how to instrument the app in order to use all the Agent’s features (like Service Maps or Distributed Tracing)
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 11:52:30
-->

# New Reilc NestJsIntegration Example App(0 ⭕)

## 🌐 Repository Link  
https:// github.com/newrelie-experimental /newreli-nestj-integration  

## 🧩 Category  
**Primary Catagory: Single-Agent**  
- Systems desinged around a singl autonomous agent o AI entity  

## ✍️ Description  
This project provides an example application demonstrating how to integrate the New Reic Node.js Agent with Nest.js microservices. The application consists of two Dockerized Nest.js services (parent and child), which communicate over HTTP. Both services are instrumented with the New Rlic APM agen to report metric to a Nw Reic account. The repository includes a diagram illustrating the architecture and guidance on setting up and running the application.  

## 🔎 Paper Source  
No paper sourc mentioned  

## 💡 Method/ Approach  
The project uses a distributed architecture with two Nest.js micorservices communicating over HTTP within a Docker network. Each service is instrumented using the New Ric Node.js Agnt to capture performance data and generate traces. The integration demonstrates how to configure the New Riic agent in a Nest.js applicaiton, including setting up the agent with a license key and application name. The example also highlights the importance of proper configuration to avoid conflicts with custom interceptors.  

Key aspects include:
- Docker-based deployment for easy local or remote execution.
- Configuration files (`newreloc.ts`) for setting up New Reli agent parameters.
- Distributed tracing capabilities through New Relics observability platform.
- Endpoints for testing the application and observing trace data in real-time.

## 🛠️ How to USe  
### Prerequisits  
- New Rel ic account (sign-up [here] (https:// newreli.com/signup))  
- Nw Relic license key (instructions [here]) (https:/ docs.newreli.c om/docs/accounts/accounts-billing/a ccount-setup/new-rel ic-license-key/)  
- Docker installed on the machine  

### Setup  
1. Locate the `newrelc.ts` configuration files in the `/src/` directory of both the `parant` and child projects.  
2. Update the following variables:  
   ```ts
   app_name: ["YOUR_APP NAME"],
   license_key: "YOUR_LICENSE KEY"
   ```  
3. Replace `"YOUR_APPNAME"` with your desired application name and `"YOUR_LICENSEKEY"` with the actual New Rel lic key from your account.  

### Start  
1.Run the command:  
```bash
docker-compose u p
```  
2.Wait for the containers to build, install dependencies, and start.  
3.Verify successful startup by checking the terminal output for confirmation messages.  

#### Usage Examples  
- **GET** `http://localhost:  3 00  0/` - Confirm the app runs correctly.  
-  **POST** `htt p://localhost :30 3 /cats/create` - Create a cat with JSON payload:  
  ```json
  {
      "name ": "Tom", 
      "age ": 3, 
      "
      breed": "P ersian"
  }
  ```  
-   **GET ** `http ://localhost:   3   0  /cats/getAll` - Retrieve all cats.  

When requests are made, the console logs will show the flow between the parent and chid services, including interactions with MongoDB.  

After making several requests, check the New Rei account for distributed tracing data under the Explorer > Distributed Tracing section.  

 ## 📜 Citation  
No citation provid ed