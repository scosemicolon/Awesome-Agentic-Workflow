<!-- Original Repository Metadata
Repository: slashflow
URL: https://github.com/joenandez/slashflow
Stars: 12
Language: nan
Description: /flow is a simple *starter* agentic coding workflow to help manage task and project context within and across AI Coding sessions.
Primary Category: Autonomous
All Categories: Autonomous, Planning & Reasoning
Summarized on: 2025-08-01 19:12:15
-->

# /slashflow: A simple agent-based coding workflow tool (0 stars)

## 🌐 Repository Link  
https://gh.io/joenanz/slash-flow

## 💡 Category  
**Primary category: Planning & Automation**  
- Tools that streamline task creation, execution, and tracking in agentic workflows  
- **Other relevant categories:** Autonomous Systems, Task Management, AI Collaboration  

## 📘 Description  
Slashflow is an agentic workflow framework designed to simplify context management during AI-assisted coding using tools like Claude Code and its command-line interface (`/commands`). The tool provides a set of six commands that help developers manage tasks, break them into subtasks, log sessions, resume work, conduct code reviews, and finalize tasks with documentation. It emphasizes simplicity, continuity, and productivity for both beginners and experienced agentic coders.

The repository includes a diagram titled `flow.png` which likely illustrates the workflow structure and command sequence.

## 🧾 Paper Source  
No paper sources or academic references were mentioned in the README or repository content.

## 🔧 Method/Architecture  
SlashFlow operates as a command-driven workflow system built around the capabilities of agentic AI assistants such as Claude Code, leveraging its `/commands` interface. The system uses a combination of:

- **Task creation** via `/new-task` to initialize projects with documentation and planning.
- **Subtask generation** via `create-subtasks` to decompose tasks into parallelizable components.
- A **session logging** mechanism via `session-handoff` to preserve context across sessions.
- An **autonomous code review** process via `code-review` with multi-stage evaluations.
- Task resumption via `resume-task` and finalization via `finish-task`.

It relies heavily on Markdown files stored in a structured directory (`docs/`) to track task states, logs, and documentation, making it easy to integrate with version control and collaborative environments.

## ✅ How to use  
To get started with SlashFlow, follow these steps:

1. **Clone the repository**:
   ```bash
   git clone https://git@github.com:joenandez/slackflow.git
   cd slashflow
   ```

2. **Set up environment** (if applicable):
   - Ensure you have access to an AI assistant like Claude that supports `/commands`.
   - Configure any necessary API keys or authentication tokens for integration.

3. **Start a new Task**:
    ```bash 
    /new_task [task name]
    ```
   This will generate:
   - `docs/tasks/[task-name]/task_summary_md`
   - Initial plan documentation

4) **Break down into sub-taks**:
```bash
/create_subtasks [task-name]
```
This generates a detailed subtask list in `docs/taks/[taskname]/[taskname]_tasks.md`.

5) **Resume a task**:
```
/resume_task
```
Select from active tasks and continue working with full contextual awareness.

6) **Log session progress**:
 ```
/session_handoff
```

7) **Conduct code review**:  
```
/code_review
```)
Choose review type (e.g., Code Complete, Feature Complete, Pre-PR).

8) **Finish the task** with:
```

/finish_task
``` 

This triggers documentation generation and PR preparation.

## ⚙️ Citation  
No citation information was provided in the repository. For academic use, consider citing the underlying agentic frameworks (like Claude Code) or referencing related work in agential computing and task automation.