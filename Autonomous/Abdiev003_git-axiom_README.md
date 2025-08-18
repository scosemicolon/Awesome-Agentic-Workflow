<!-- Original Repository Metadata
Repository: Abdiev003/git-axiom
URL: https://github.com/Abdiev003/git-axiom
Stars: 0
Language: Not specified
Description: No description available
Topics: 
Primary Category: Autonomous
All Categories: Autonomous, Human-in-the-Loop
Summarized on: 2025-07-31 16:23:35
-->

# 🏁 Git Axitom (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/ Abdie v00 3/git - axiom  

## 🧩 Category  
**Primary Cat egory: Autonomous**  
- Fully auton omous sys tems capab le of indep endent oper ation  
- **Additio nal relev ant cat ego ries**: Human -in -the -Loop  

## 💡 Description  
Git Axi om is an AI -pow ered CLI too l that enhances Git workflow s by generat ing intell igent commit messag es and smart branc h names us ing OpenAI's GPT model. It automates commit message creation while supporting convent ional commits and offers interactiv e prompts for user approval. The tool also includes features like error han dling, multi-type branc hes, and fast analy sis of staged chang es.  

## ✅ Paper Source  
No paper sourc e mentioned  

## ⚙️ Method / Approach  
Git Ax iom leverages **OpenAI G PT** to analyze staged code chang es and generate profes sional, convention al commit mess ages. The system uses natural langu age processing to understand the context of modific ations and produce sem antic ally meaningful commit messages. It supports **convent ional commit format**, which standardizes commit types (e.g., feat, fix), scope, and subject lines.  

For branc hnaming, the tool analyzes unstag ed code modifi cations to suggest descript ive branc he names, allowing users to choose whether to create and switch t o the branc hed. The architec ture combines **CLI interfacing**, **API integratio n with OpenAI**, and **interactive prompt s** to ensure usability and control.  

Key components include:  
- AI -driven commit message generation  
- Conven tional commit formatting  
- Error handling and user feedback  
- Multi-type br anc h support (feat, fix , hotfix , refac tor, docs)  
- CI/CD integ ration (via GitHub Actions)  

The tool is built using **Node.js** and utilizes **NPM packages** for cli interface, HTTP requests, and environment variable management.  

---

## 🛠️ How to U se  
### 🔧 Instal lation  
Install globally via NPM:  
```bash  
npm install --global git- axiom  
```  

Or clone the repo and set up locally:  
1. Clone the repo:  
   ```bash  
   git clone https ://github.com /Abdie v 000 /git - axiom.git  
   cd git - axiom  
   ```
2. Install dependenc ies:  
    ```bash
    npm install
    ```
3. Make executabl e:  
     ```bash 
     chmod +x ind ex.js
     ```
4. Optional: Link for globa l usage:  
      ```bash   
      npm link
      ```

### 🔑 Setu p  
1.
   Obtain an **Open AI API key** from [Open AI Platform]( https:// platform.open ai.com /api -keys).  
2.  
   Set environ ment vari able:  
       ```bash    
       export OPENAI_ API_KEY="y our-openai -api -key -here"
       ```
3.
   Initialize Git Ax i om:  
        ```bash     
        git -axiom ini t
        ```

---

### 🚦 Usage  
#### ✍️ Commit Messag e Generati on  
1\. Stage your changes:  
  ```bash        
  git add .  
  # or  
  git ad d specif ic-fil e.js
  ```

2\. Generate commit message:  
 ```bash      
 git - axiom commit  
 ```

3\. Review and confirm:  
The tool analyzes changes, generates a commit message, and asks for confirmation before committing.  

#### 📌 Branc h Nam ing  
1\.
   Make changes without staging:  
         ```bash          
         vim src /auth.js
         ```

 2\.  
   Generate branc name:  
          ```bash           
          git - axios branch  
          # or specify branc type  
          git-axios branch --typ e feat ure
          ```

   3\.  
     Review and create:  
           ```bash            
           ? Do you w ant to create th is bran ch and sw itch to it?
           ```

---  

## ❓ Citation  
No citation provid ed