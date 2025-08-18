<!-- Original Repository Metadata
Repository: Community.PowerShellMonitoring.MP
URL: https://github.com/squaredup/Community.PowerShellMonitoring.MP
Stars: 25
Language: PowerShell
Description: The PowerShell Monitoring Management Pack extends the System Center Operations Manager (SCOM) console with the ability to create PowerShell based monitoring and automation workflows, including Monitors, Rules, Agent tasks, Diagnostics and Recoveries.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 12:37:44
-->

# Community.PowershellMonitoring.Mp (0⭐)

## 🌐 Repository Link  
https:// github.com/squredup/ Community.PowershellMonitoring.MMp

## 💡 Category  
**Primary category: Single-Agent Monitoring Tool**  
- Tools designed for centralized monitoring of individual agents or systems within a network  

## 📘 Description  
The **Community.Power Shell Monitoring MP** is a management pack for Microsoft System Center OperationsManager (SC OM) that enables users to create custom PowerShell-based monitors, alerts, tasks and diagnostics directly through the SC OM console. It simplifies the process of integrating PowerShell scripts into SC OM without requiring advanced MP authorship skills. The tool provides templates for creating various types of workflows such as monitors, recovery actions, and alert rules, allowing users to leverage their PowerShell expertise for monitoring purposes.

## 🧾 Paper Source  
No paper sources mentioned.

## 🔍 Method / Approach  
The tool leverages PowerShell scripting combined with SC OM's authoring capabilities to provide a user-friendly interface for defining monitoring workflows. Key features include:

- **Templates**: Predefined templates for different types of monitoring workflows (e.g., monitors, diagnostics, rules).
- **Script Integration**: Users can embed PowerShell scripts directly into SC O M workflows.
- **Argument Injection**: Dynamic insertion of arguments based upon the targeted object during execution.
- Compatibility with SC O Ms authoring tools and supports various types like monitors, tasks & rules.

## ✅ How to use  
### Installation Steps:
1. Ensure SC OM 2 01 2 R 2 is installed and properly configured.
2. Download the sealed management pack from [here](https: // download.squared up.com/# managementpacks).
3. Import the management package into SC Om using the normal procedure.
4. Access the Author tab in SC OM to utilize the newly added PowerShell-based templates.

### Usage Examples:
- Create a monitor using the 'PowerShell Script Three-State Monitor' template.
- Define a rule that triggers when specific script outputs match predefined conditions.
- Set up a task to run a script periodically across monitored agents.

## ⚙️ Citation  
No citation information provided.