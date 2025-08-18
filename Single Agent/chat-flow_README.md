<!-- Original Repository Metadata
Repository: chat-flow
URL: https://github.com/prompt-engineering/chat-flow
Stars: 690
Language: TypeScript
Description:  ChatFlow  - AI-based chat flow framework, personalize your ChatGPT workflows and build the road to automation。ChatFlow —— 打造个性化 ChatGPT 流程，构建自动化之路 
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-07-31 21:42:12
-->

# ChatFLOW - Personalized ChatGTP Workflows and Automation (0⭐)

## 🌐 Repository Link  
https:// github.com/promise-engineering /chat-flow  

## 🧩 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
ChatFlow enables users to personalize their ChatGPTY workflows and automate tasks through customizable chat flows. The project includes a web interface for creating and managing flowcharts that integrate with ChatGTY, along with deployment instructions for VercelandPlanetscaldatabases. It also features screenshots and an online demo at [https://prompt-phodal.com](https:/prompt-phodl.com).  

## 💡 Paper Source  
No paper sourcementioned  

## 🔧 Method/ Approach  
ChatFLOW uses a combination of frontend and backend technologies to enable workflow automation. Key components include:  
- **Flowchart Rendering**: Uses libraries like `ReactFlow`, `dagre`, and `DotParser` to visualize and layout graphs.  
- Data Handling: Utilizes `jsonpath-plus` and `expr-eval` for parsing JSON paths and expressions.  
Components such as `JsonViewer`, `DataTable`, `MarkdownViewer`, and`MermaidViewer` help render various types of data.  
The system relies on a server-side database via PlanetscalenotablyMySQL, and supports real-time interaction through WebSocket with `Rx.js`.  

## ⚙️ How toUse  
### Deployment Steps  
1. Clone the repository:  
   ```bash
   git clone https:// github .com/prompt -engineering/chat-flow.git
   ```
2. Set up Planetscaleroots:  
    - Login to Planescale: `psacle auth login`
    - Create a database password: ` pscale passwordcreate <DATABASE NAME> < BRANCH NAME> PASSWORD NAME>`
    - Push database: `n px prisma d b push`
3. Configure Verceldatabase URL and encryption key:  
     - Set environment variables: `DATABASE URL` and`ENC KEY` in `.env`.  
4. Deploy on Verce: Connect your GitHub repo to Vercelsand deploy.  

### Local Usage  
1.Clone the repo.  
2.Configure `.env`:  
   - Set`DATABASE_URL`(from Planetscaledatabase)  
   -- Set`ENC_KEY`(generated via `node script/gen- enc.js`)  
3.Install dependencies:  
```bash
npm install
```
4.Run development server:  
```
npm rundev
```

## 📘 Citation  
No citationprovided