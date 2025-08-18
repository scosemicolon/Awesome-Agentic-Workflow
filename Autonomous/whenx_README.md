<!-- Original Repository Metadata
Repository: whenx
URL: https://github.com/edmar/whenx
Stars: 53
Language: Python
Description: Event-Driven Autonomous Agents. create alerts in the form of "When X happens, then do Y". In this initial version, we are only supporting email alerts in the form of "When X happens, send me an email report".
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 06:51:37
-->

# Whenx: Event-Based Autonomous Alert System (0⭐)

## 🌐 Repository Link  
https:// github.com/ edmar /whenx  

## 🧩 Category  
**Primary category: Autonomous**  
- Autonomous systems with self-directed behavior  
- **Supporting evidence**: Keywords include "autonomous agents", "event-driven", and "continuous monitoring"

## 📘 Description  
WhenX is an experimental system designed to monitor events on the web and trigger automated alerts. It operates through a set of specialized agents—Captain, Scout, Sentinel, Soldier—that collaborate to detect changes and execute predefined actions, primarily sending email reports. The project includes architectural diagrams and screenshots illustrating the agent interactions and system flow. The interface features a command-line tool for managing alerts and monitoring activity.

## 🖋️ Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔍 Method/ Approach  
Whenx employs a multi-agent architecture where each component plays a distinct role:  
- The **Captain** orchestrates the creation of a team consisting of a Scout (information gatherer), Sentinel (change detector), and Soldier (action executor).  
- A **Scout** collects observational data by querying the web periodically.  
- An **Sentinel** analyzes recent observations to detect meaningful changes.  
The system supports alerts in a "When-X-happens-do-Y" format, currently limited to email notifications. It uses a relational database via Alembic for migrations and relies on Resend for email delivery.

## ✅ How to use  
### Installation  
1. Install dependencies using Poetry:  
   ```bash
   $ poetry install  
   ```
2. Initialize the database:  
    ```bash  
    $ poetry runalembicupgradehead  
    ```
3. Configure environment variables by copying `.env.example` to `.env` and filling in required fields (e.g., Resend API keys).

### Usage  
1) **Create a new mission (alert)**:  
```bash  
$ python-m whenxcreate--mission"WhenHarukiMurakami releasenewbook."  
```

2) **Run the monitoring system**:  
``` bash  
$python -mwhenxmonitor  
```
The system creates daily snapshots ("Observations") and compares them to detect significant changes, triggering email alerts if necessary.

3) **List all alerts**:  
   `python - m whenxlist`

4) **Delete an alert**:  
`python -mm whenxdelete--id <alert-id>`

## 🎯 Citation  
No citation information or academic attribution details were provided in the repository.