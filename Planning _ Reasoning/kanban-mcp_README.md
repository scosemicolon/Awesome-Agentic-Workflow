<!-- Original Repository Metadata
Repository: kanban-mcp
URL: https://github.com/eyalzh/kanban-mcp
Stars: 5
Language: TypeScript
Description: MCP server providing kanban-based task management memory for complex multi-session workflows with AI agents
Primary Category: Planning & Reasoning
All Categories: Planning & Reasoning
Summarized on: 2025-08-02 04:20:33
-->

# MCP Kaban Task Management System (0 stars)

## 🌐 Repository Link  
https:// github.com/ eyal zh/ kanban-m cp

## 💡 Category  
**Primary category: Planning and Reasoning**  
- Systems designed for task organization, workflow tracking, and structured planning  
- **Supporting evidence**: Keywords like "planning", "task management", and "kan ban" indicate focus on structured workflows and reasoning processes  

## 📘 Description  
This repository provides an MCP (Machine Control Protocol) toolset for implementing kanban-style task management systems tailored for AI-assisted development. It enables AI agents to document their work through structured task boards, supporting both planning and execution phases. Key features include WIP (Work-In-Progress) limits, embedded SQLite database, a web interface for monitoring and manual task editing, and predefined prompts for initiating and resumming workflows.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the documentation.

## 🔧 Method/ Approach  
The system uses a combination of backend services, a relational database (SQLite), and a frontend web interface to manage kanban task boards. The core components include:

- **Kanban Board Architecture**: Tasks are organized into columns representing different stages of completion (e. g., To-Do, In Progress, Done). Each task has metadata such as title, content, and status.
- **WIP Limits**: Columns have defined capacities to control concurrent task processing.
- RESTful API Endpoints: Provide CRUD operations for managing boards and tasks, enabling integration with external AI assistants or clients.
- Embedded Database: SQLite stores board and task data locally, ensuring persistence across sessions.
- Web Interface: A simple UI allows users to view and modify tasks directly, enhancing usability and transparency.

## ✅ How to use  
### Installation Steps  
1. Clone the repository:  
   ```bash
   git clone https:// github. com/ ey alzh/ kan ban-m cp
   ```

2. Install dependencies for submodules:  
```bash
npm install --prefix sh ared/db
n pm install -- prefix mcp-s erv er
npm ru n buil d -- prefix sh aredb
npm r un b uild -- prefix mc p-s erv e r
```
3. Configure the MCP Server in your client (like Claude Desktop):  
```json  
"m c pServers": {  
    "k anban-mc p": {   
        "com mand": "nod e",  
        "arg s": [  
            "/pa th/t o/r epo/mc p-s erver/d ist/s erv er.js"  
        ],  
        ...
    }  
}  
```

4. Alternatively, use Docker:  
- Build the Docker container:  
  ```bash  
  docker build - t mcp/ mcp- kanban .  
  ```
- Run the container with volume mapping:  
 ```bash 
 docker run -- rm - i - v / path / to / db :/ m cp mcp / mcp - kanban
 ```

### Running the Web UI  
1 Build and run the web server:  
```
npm install - prefix web-server && npm run build - prefix we b-server
M CP_K ANBAN_ DB_F OLER_P AT H= / pa th / to/ db npm run st art - prefix w eb-server
```  
2 Access the UI via browser:  
http://localhost :82 21  

### API Usage Examples  
- Create a board:  
`POST /api/create-kan ban-board` with body `{ "name": "Project X", "projectGoal": "Develop MVP" }`  
- Add a task:  
 `POST / api/add-task-to-b oard` with `{ "boardId": "1", "title": "Design UI", "content": "# Design UI\n- Sketch wireframes" }`

## 🖋️ Citation  
No citation information was provided in the repository.