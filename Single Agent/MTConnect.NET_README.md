<!-- Original Repository Metadata
Repository: MTConnect.NET
URL: https://github.com/TrakHound/MTConnect.NET
Stars: 111
Language: C#
Description: Fully featured .NET library in C# to build MTConnect Agent, Adapter, and Client Applications. Pre-built Agents with Windows Installers. Support for Windows and Linux. Supports MTConnect Versions up to 2.4. Supports .NET Framework 4.6.1 up to .NET 8
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 02:42:56
-->

# MT Connect.NET (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/ Trak Hound/ MTConnect. NET  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
MTConnect. Net is a full-featured, open-source [.NET]( https:// dotnet. microsoft. com/) library for implementing MTConnect agents, adapters, and clients. It provides tools to interact with the MTConect protocol, supporting versions up to v2\.5. The project includes a pre- compiled agent application, an adapter framework, and libraries for integrating MTConnect functionality into customapplications. Key features include module-based architecture, data validation, unit conversion, and support for multiple communication protocols like HTTP,MQTT, andSHDR.  

## 💡 Paper Source  
No paper sourcementioned  

## ⚙️ Method/ Approach  
The project uses a modular architecture for both agents and adapters, allowing flexible configuration and extensibility. It leverages the MTConnection SysML model to generatesource files, ensuring compatibility with the latest standards. The system supports persistent buffers, automatic unit conversion,data validation, and secure communication via HTTPS/TLS. Communication protocols include HTTP, MQTTS, and SDR, with support forkinds of data streams (probe, current, sample). The library also includes Python input processors for transforming data before ingestion into the agent.  

The MTConnectAgent class handles version compatibility by filtering data according to the requested MTConnect version during output. The framework is designed for integration with cloud platforms (AWS, Azure), databases (SQL, Redis), and custom dashboardequipment monitoring systems.  

For clients, the library offers methods to request data from MTConnect Agents, including probe, current stream, asset data, and more. It supports XML and JSON formats, compression, and configurable validation levels.  

This approach ensures robust, scalable, and standardized interaction with industrial equipment and manufacturing systems.   

## 🛠️ How toUse  
### Installation  
1. **NuGet Package**: Install via NuGet package manager  
   ```bash  
   Install-Package MTConnect.Net  
   ```

2. **Docker**: Pull the Docker image from Docker Hub  
   ```
   docker pull trakhound / mtconnect. net - agent  
   docker run -d --name mtconnect-agent trakhund / mtconnet. net-agent  
   `

3. **Windows Installer**: Download the latest release from GitHub  
   [https://.github.com/ trakhoun/ mtconnect.net/ releases/ latest]  

### Usage Examples  
- **Running the Agent as a Windows Service**:  
  ```bash
  mtconnect_agent.exe --service install
  ```

- **Starting the Agent with Command Line Arguments**:  
```bash
mtconnect_agent --config config.xml --loglevel debug
```

- Using the Client Library to Request Data:  
```csharp
var client = new MTConnectClient("http://localhost:8080");
var response = await client.GetProbeDataAsync();
Console.WriteLine(response);
```

### Configuration  
- Configure the agent using XML files specifying devices, components, and data items.  
- Set up adapters to process incoming data and forward it to the agent or other systems.  
Ensure proper network settings for secure connections (HTTPS/TLS) and enable compression where applicable.  

### Integration  
- Export data to databases (e.g., SQL Server, MongoDB) using client libraries.  
Implement custom dash boards or data collection tools leveraging the MTConnec API.  
Embed the agent within your own application to eliminate the need for a separate SHDRAgent.  

---

## 📘 Citation  
No citationprovided