<!-- Original Repository Metadata
Repository: MackGPT
URL: https://github.com/alexk1919/MackGPT
Stars: 31
Language: TypeScript
Description: Create, customize, and launch autonomous AI Agents in your browser. 🤖🚀
Primary Category: Autonomous
All Categories: Autonomous, Reflection & Adaptation
Summarized on: 2025-08-01 10:37:35
-->

# DeploymentEnvironment: (⭐ 0)

## 📘 Repository Link  
https:// github.com/ alexk 19 1 9 /Mack GPT  

## 🧩 Category  
**PrimaryCategory: Autonomous**  
- Fullyautonomous systems capableofindependentoperation  
- ** Evidence**:Foundkeywords: autonomous, agents, self-directedtasks  
- Additionalrelevantcategories: Reflection &Adaptation  

## ✍️ Description  
MackGP T isanopen-sourceplatform that enablesusers tocreate,customize, anddeployautonomousAIagents directly intheirbrowser. Theprojectfocusesonbuildingself-directedAI systems thatcansetgoals, planactions, execute tasks, andlearnfromresults. Itfeatures avariety ofcapabilities includinglong-termmemoryviavectorDB, webbrowsingwithLangChain, interactionwithwebsitesandpeople,documentwriting, anduserauthentication. Theplatformiscurrentlyinbeta, withplansforfutureenhancementslikeStripeintegrationandmore.

## 🗂️ PaperSource  
No paper sourcementioned  

## 🔧 Method/ Approach  
M ackGPT leveragesmodernwebtechnologies andAI frameworks tobuild aplatform forautonomousagentdevelopment. Keycomponents include:  
- Afrontend built withNext.js 14, TypeScript, TailwindCSS, andHeadlessUI  
- Backendarchitecture utilizingNext- Auth.js forauthentication, Prisma ORM, Planetscale database, andtRPC fortypesafetypesafeAPIs  
- Integration withexternalAI services likeOpenAI throughAPI keys  
- Modular design allowing forcustomizableagentbehaviorsthroughtaskplanning andlearningmechanisms  
- Support forbothlocaldevelopment andcloud-based deployment viaDocker, Docker Compose, andGitHub Codespacess  

## ⚙️ HowtoUse  
Togetstarted withMackGT P:  

### 📦 Installation Options  
1. **Docker Setup**  
   ```bash
   ./setup .sh --docker  
   ```

2. ** Docker-Compose**  
    ```bash  
    ./setup. sh --docker-composer  
    ```

3 **LocalDevelopment**  
     ```bash   
     ./setup.s h --local  
     ```

4 **ManualSetup**  
      - Fork therepository  
      ```bash    
      git clone git @github.com :YOU_USER /M ackGP T.git  
      cd MackG PT  
      npm install  
      ```
      - Create a`.env`file withenvironmentvariables:  
        ```bash     
        NODE_ENV=developmen t  
        NEXTAUTH_SECRET = changeme  
        OPENAI_API KEY=changem e  
        DATABASE_URL =file:./ db.sqlite  
        ```
      ``` bash  
      ./prisma /useSqlite. sh  
      npx prism a db push  
      np m run dev  
      ```

### ☁️ GitHub Codespace  
1.Click "Code", then "Codespac es".  
2.Run `bash./setup. s h --loc al` inthe terminal.  
3.AddyourOpenAI APIkeywhenprompted.  
4.Openinbrowser oncebuild completes.  

## ❓ Citation  
No citationprovided