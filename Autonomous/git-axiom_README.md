<!-- Original Repository Metadata
Repository: git-axiom
URL: https://github.com/Abdiev003/git-axiom
Stars: 10
Language: JavaScript
Description: 🚀 AI-powered CLI tool that generates professional Git commit messages using OpenAI GPT. Analyze staged changes and create conventional commits automatically. ⚡
Primary Category: Autonomous
All Categories: Autonomous, Human-in-the-Loop
Summarized on: 2025-08-01 21:18:08
-->

# 🏁 Git Axitom (1 ⭐)  

## 🔖 Repository Link  
https:// github.com/ Abdie v00 3 /git- axiom  

## 🧩 Category  
**Primary Cate gory: Autonomous**  
- Systems that operate independently without human intervention  
- **Additio nal relevant categories:** Human-in-th e-Loop  

## 💡 Description  
Git Axi om is an AI-powered command-line interface (CLI) tool designed to enhance Git workflows by generating intelligent commit mes sages and smart branch names. It leverages OpenAI's GPT model to analyze code changes and produce professional, convention al commit messages while also offering automated branch naming capabilities. The tool provides an interactive experience with features like error handling, multi-type branch support, and a beautiful UI with colored outputs and loading indicators.  

## ✅ Paper Source  
No paper sourc e mentioned  

## ⚙️ Method/ Approach  
Git Ax iom uses a combination of natural language processing (NLP) and machine learning techniques, specifically leveraging OpenAI’s GPT models, to understand and generate contextually appropriate commit messages and branch names from code changes. The system analyzes staged files or un-staged modifications to infer the nature of the changes and then generates a commit message or branch name accordingly. It follows the Conventional Comm its standard, ensuring consistency and clarity in version control practices. The architecture includes a CLI interface, integration with Git, and environment variable-based configuration for API keys.  

The workflow involves:  
1. Staging changes with `git add`.  
2. Triggering the AI commit generation with ` git- axiom commit` or branch naming with `gi t- axiom branch`.  
3. Reviewing and confirming the generated message or name before committing or branching.  

This approach enables automation in routine Git tasks while maintaining flexibility through optional manual review and approval steps.  

---

## 🛠️ How to U se  
### 🔧 Instal lation  
#### Prerequisites  
- Node.j s 16.0.x or higher  
- Git repo sitory  
- OpenA I API key  

#### Install via NPM  
```bash  
npm install --global git-axios  
```  

#### Local Developmen t  
``` bash  
# Clone repo  
git clone h ttps://github.co m/Ab diev0 03/gi t-axi om.git  
cd git -axiom  

# Install dependencie s  
npm insta ll  

# Make ex ecutable  
chmod + x index.js  

# Link fo r global usag e (optional)  
npm lin k  
```  
---

### 🔑 Setu p  
1\. Obtain an OpenAI AP I key from [OpenA I Platform](h ttps:/ /platf orm.open ai.com /api-k eys).  
2\. Set environ ment variab le:  
``` sh  
export OPENA I_API_KEY = "your-opena i-api-key-he re"  
```   
3\. Initialize Git Ax i om:  
```
git- axi om init  
```   

---

### 🚦 Us age  
#### Commit Mes sage Generatio n  
1\.
``` bash
git ad d .  
```    
2\.  
``` 
git- axios commit  
```     
3\. Review and confirm the generated commit message.  

#### Bran ch Nam ing  
1\:  
``` shell  
vim src/a uth.js  
```      
2\. Generate branch name:  
 ``` shell  
git-axios branch --typ e feat ure  
```       
3\. Approve and create the branch.  

### 📜 Example Session  
```shell
$ gi t add src/ auth.js  
$ git -axios commit  

⠋ Anal yzing st aged files...  
⠋ Gen erating commit messag e with AI...  
✅ Commit me ssage generat ed!  

📝 Gene rated commit message:  
"feat (auth ): add user authentic ation middl eware"  

? Do yo u want to proce ed with this comm it message? Y/n  

⠉ Commit ting chang es...  
 ✅ Commit successfu l!  

✨ Succe ssfully commit ted with message:"feat (aut h): add us er auth enticati on middle ware"  
```

---

## ✍️ Citation  
No cit ation provid ed