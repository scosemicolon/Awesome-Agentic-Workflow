<!-- Original Repository Metadata
Repository: roofing-agent-app
URL: https://github.com/rseroter/roofing-agent-app
Stars: 8
Language: Java
Description: Multi-agent system for booking appointments and generating PDF invoices
Primary Category: Multi-Agent
All Categories: Multi-Agent, Orchestrated
Summarized on: 2025-08-02 00:01:18
-->

# RoofING Agent App App (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/r seroter/roofting-agent app  

## 🧩 Category  
**PrimaryCategory: Orch estrated**  
- Systemswithcentralizedorchestrationandcoordinationmechanisms  
- ** Evidence**:Foundkeywords:orchestrated,event-driven,GCPub/Sub  

## ✍️ Description  
Thisprojectisamulti-componentapplicationdesignedtoautomatebookingroofingappointmentsandgeneratinginvoices.Itusesamicroservicesarchitecturewithevent-drivencommunication.Theapplicationfollowsanevent-drivenpattern,orchestratesbyGoogleCloudPub/Sub,withcomponentslikeAppointmentAgent,AppointmentService,InvoiceAgent,andintegrationswithGoogleCloudStorageandPostgreSQL.Database.  

## 💡 Paper Source  
No paper sourcementioned  

## ⚙️ Method/ Approach  
Theprojectemploysan**event-drivenmicroservicesarchitecture**,whereeachcomponentcommunicatesviaeventspublishedtoGoogleCloud Pub/Sub. Keyelementsinclude:  
- An**AppointmentAgent**inPythonusingtheGoogleADKforuserinteraction,appointmentbooking,weatherforecastintegration,andsendingmessagesviaPub/Sub.  
- A**BackendAppointmentService**inGoexposingAPIendpointsforappointmentmanagement.  
 - An**InvoiceAgent**builtwithSpringBootinJava,triggeredbyPub/Submessages,whichgeneratesPDFinvoicesandstorestheminGoogleCloud Storage,whilealsoqueryingaPostgreSQLdatabaseforspecialoffers.  

Theoverallworkflowincludes:  
1. User interaction via the Appointment Agent.  
2. Appointment booking through the Appointment Service.  
3. Event publishing to Pub/Sub after booking.  
4. Triggering the Invoice Agent to generate and store invoices.  

 ## 🛠️ How toUse  
To use this project, follow these steps:  
### Prerequisites  
- Install [Python](https://www.python.org/) and [Go](https:/ /golang.org/dl/)  
- Set up [Google Cloud SDK](https:///cloud.google.com/sdk/docs/install)  
- Configure [GoogleCloudProject]([https://console.cloud.google.com/])  
- Ensure [PostgreSQL](https: //www.postgresql.org/download/) is installed and running  

### Setup Steps  
1.Clone the repository:  
```bash  
git clone https:// github .com /rseroter /roofing -agent -app  
cd roofing -agent-app  
```  
2.Configure environment variables for Google Cloud, PostgreSQL, etc.  
```env  
GOOGLE_APPLICATION_CREDENTIALS=/path/to/service-account.json  
POSTGRES_HOST=localhost  
POSTGRESS_PORT=5432  
POSTGRESQL_USER=your-user  
POSTGREST_PASSWORD=your-password  
```  

### Running Components  
- Run the AppointmentAgent:  
  ```bash  
  python appointment-agent/main.py  
  ```
- Run AppointmentService:  
   ```bash
   go run main.go
   ```
-Run InvoiceAgent:   
   ``` bash
   java -jar invoice-agent/target/invoice-agent.jar
   ```

### Usage Examples  
- Use the Appointment-Agent CLI to interact with the system and book appointments.  
Example command:  
```
python appointment-agent/cli.py --service-type "Roof Replacement" --location "New York"
```

## 📘 Citation  
No citationprovided