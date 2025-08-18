<!-- Original Repository Metadata
Repository: Inventory
URL: https://github.com/Maarckz/Inventory
Stars: 11
Language: Python
Description: INVENTORY is a lightweight web dashboard that pulls hardware, OS, and network data from Wazuh's API, presenting it in a simple interface for IT teams. It uses Wazuh's existing agent framework, so no additional software needs to be installed. The solution provides quick access to system details like CPU, RAM, and installed software while keeping sec
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 20:48:30
-->

# MachineInventory System with WAZUH  (0⭐)

## 🌐 Repository Link  
https:// github.com/Maanckz.Inventory

## 💡 Category  
**PrimaryCategory: Single-Agent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## 📘 Description  
ThisprojectimplementsamachineinventorysystemforcorporateenvironmentsusingWazughavingtwokeylayers:adatacollectorandawebsolutionbasedonFlask.ThecollectorinteractswiththeWazhAPItoextractdeviceinformation,suchashardware,OS,networkdetails,openports,andsavesJSONfilesbyhostname.Thewebapplicationprovidesasecureinterfacewithdashboardstatistics,machinepanels,advancedsearch,andauthenticationmechanisms.Imagesareincludedtogiveavisualrepresentationofthesystemarchitectureanddemonstration.

## 🧾 Paper Source  
No paper sourcementioned

## 🔍 Method/ Approach  
The system uses a modular architecture with two main components:  
1. **Collector Module**:  
   - Communicates with theWazhuAPIviaJWTauthentication.  
   – Collectsdatafromagentsincludinghardware,OS, networkinfo, andopenports.  
  – Classifiesdevicesas“Online”or“Offline”basedonactivityinlast30days.  
– StoresdataasstructuredJSONfilesnamedafterhostnames.  

2. **WebApplication(Flask)**:
   - Implementssecureauthenticationwithbcrypt,passwordhashing,IPblockingafterfailedattempts,andsessionexpiration.  
- Providesstatisticaldashboards(OSdistribution,CPUtypes,RAMusage).  
- Offersmachinepanelwithadvancedfilteringanddetailedviewsperhost.  
Theoverallflowis:WazuchCollector→JSONData→FlaskApp→Dashboard/Panel.

## ✅ How toUse  
1.Clone therepositoryandconfigure`.env`:  
```bash
git clone https:// githubcom/Maarckt/Inventory  
cd Inventory  
cp .env.example .env  
nano .env
```
2.Installdependencies:  
``` bash
pip install flaskbcryptrequestspython-dotnev
```)
3.ConfigureWazushredentialsin`utils/get_data.pys`andrunthecollector:  
```
python3 utilsget_data.py  
```)
4.GenerateTLS/SSLcertificates:  
`openssl req - x50 - newkey rsa40 - nodes - out ssl/cer pem - keyout ssl/keypem - days 356`
5.Startthewebapplication:  
python app.py  
Defaultlogin:admin/password:Meuadmin

## ⚙️ Citation  
No citationprovided

---  
*Note: The repository appears to focus on a single-agent system where the WAZUh agent serves as the primary data source, making it suitable for categorization under "Single Agent."*