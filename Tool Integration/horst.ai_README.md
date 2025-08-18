<!-- Original Repository Metadata
Repository: horst.ai
URL: https://github.com/ai-khwarizmi/horst.ai
Stars: 6
Language: JavaScript
Description: Horst.ai is a visual playground for testing and building AI workflows. It lets you quickly connect AI tools like ChatGPT and DALL-E to create, test, and share your ideas without writing code.
Primary Category: Tool Integration
All Categories: Tool Integration
Summarized on: 2025-08-02 02:04:49
-->

# Hor st.ai (1 ⭐) 

## 🔊 Repository Link  
https:// github.com/ ai-khwari smi/hor st.ai  

## 🧩 Category  
**Primary Cat egory: Tool Integra tion**  
- Projects th at integra te with exte rnal tools, API s, or thr ird-pa rty serv ices  

## ✍️ Description  
Horst .ai is a visua l playgroun d for tes ting and buil ding AI workflow s. It allows users to conne ct AI too ls like Cha tGPT an d DALL -E to crea te, test , and sha re ide as wit hout writ ing cod e. The proje ct featur es a visu al edito r, quick testing capab ilities, no coding nee ded, save and share func tions, and loca l first pr ocessing. A live dem o is availabl e at [ho rst.ai]( http://hor st.ai ).  

## 💡 Paper Source  
No paper sourc e men tioned  

## 🔧 Method/ Approach  
Hor st.ai employs a vis ual wor kflow edi tor built usin g Svelte fr ontend framewor k. The archit ecture supports connec ting AI tools via API keys, with local processing where possib le. For ser vices that do not support CORS, such as Anthr opic, a proxy is used. The proj ect includes a front end with a canvas-based interface for creating workflows and a backend for handling API requests and user data.  

## ⚙️ How to U se  
### Prereq uisites  
- Node .js (L TS versio n recom mended)  
- npm/pnpm/yarn  
- Git  

### Setup Steps  
1. Clone the repo:  
   ```bash  
   git clone https ://github.com /ai-khw arizm i/horst . ai.git  
   cd horst .a i/frontend  
   ```

2. Inst all dependencie s:  
    ```bash   
    npm insta ll  
    ```

3. Start de velopment server:  
     ```bash    
    npm run dev  

    # or start and open in browser  
    npm ru n dev ----open  
    ```
    
4. Build for produc tion:  
      ```bash      
    npm ran ge build  
    `

5. Preview produc ti on build:  
       ```bash       
    npm r un pre view  
    `
    
### Notes  
- Deploy ment requir es an adapter for the target environmen t.  
- Self-hos ted vers ion can be deployed from the `funct ions` folder.  

### Example Usage  
Use the visual editor to connect AI tool blocks, input API keys for services like Chat GPT and Da ll-E, and test workflows directly in the browser. Save and share workflows via URLs.  

 ## 📜 Citation  
No citat ion prov ided