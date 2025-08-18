<!-- Original Repository Metadata
Repository: stagewise
URL: https://github.com/stagewise-io/stagewise
Stars: 5018
Language: TypeScript
Description: stagewise is the first frontend coding agent for existing production-grade web apps 🪄  -- Lives inside your browser 💻 -- Makes changes in local codebase 🤓 -- Compatible with all kinds of frameworks and setups 💪
Primary Category: Tool Integration
All Categories: Tool Integration, Hybrid
Summarized on: 2025-07-31 19:27:54
-->

# < img src=" https:// github.com/stage wise-io/assets /blob/main/media /logo.png? raw=true"alt="stagew ise logo"width="4 8"height="46"style="border -radius:  5 0%;vertical -align:middle;margin -right: 1 2 px;" />stagewise ( 0 ⚠ )

## 🔊 Repository Link  
https:// github .com/stagew ise-io/stagewise  

## 🎯 Category  
**PrimaryCategory: ToolIntegration**  
- Projects th at integrate with exte rnal tools, API s, or thir d-party services  
- **Evi dence**: Found keyword s: extension, plugin s, framework -specific integrations  
- Additional releva nt categories: Hybrid  

## ✍️ Description  
stagewise is a frontend coding ag ent designed for production cod ebases. It allows developers to interactively modify UI elements by describing changes and selecting target areas directly within the browser. The tool provides a seamless experience by leveraging real-time context from the web application, eliminating the need to manually input element details or file paths. It supports multiple frameworks and offers extensibility via plugins. A demonstration video is included to showcase its capabilities.  

## 🔍 Paper Source  
No paper sourc e mentioned  

## 💡 Method / Approach  
stagew is e operates as a CLI tool and VS Code extension that integrates with web applications during development. Its core mechanism involves:  
- Providing a toolbar component for each supported framework (React, Next.js, Nuxt)  
- Enabling users to select UI elements and describe desired changes  
- Using browser-based context to generate precise code modifications  
- Supporting customization through plugins and configuration options  

The architecture combines a command-line interface with a frontend extension, allowing developers to work within their existing development workflows while enhancing productivity through automated code generation.  

##
## 🧰 How toUse  
### Installation & Setup  
1. **Start your web application in development mod e**  
   ```bash
   npm run dev
   ```
   or  
   ```
     pnpm dev
     ```

2. **Run stagewise from the terminal**  
    ```bash  
    npx stagew ise  
    ```
    or (for pnpm users):  
    ```

    pnpm dlx stage wise
    ``

3. Follow the CLI setup guide to configure your stagew ise account  

### Framework-Specific Integration  
#### React.js  
Import and initialize the toolbar component in the main entry point:  
```tsx  
import { Stric tMode }from 'react';  
import{ createRoot} from 'reac t-dom/client';  
impor t App from'./App.ts x';  
imp ort { Stage wiseToolbar }from '@stagewise/toolbar-reac t';  

cre ateRoot(document.getElementById('root')) .render(  
  <Stric tMod e>  
    <Ap p/>  
  </Stric tm ode>,  
);  

docum ent.addEventList ener('DOMContentLoaded ', () => {  
  const toolb arRoot = docu ment.creat eElement('div');  
  toolb barRoot.id='stagewis e-toolbar-root ';  
  docu ments.body.appendChil d(toolbarRoot);  

  cre ateRoot(toolbarRoo t).render(   
    <Stri ctMode>  
      <Stage wiseToolbar config ={toolbarConfig}/>  
    </Stri ctmode>  
  );  
});  
```

#### Next.js  
Include the toolbar compone nt in your layout file:  
```
import { Stage wiseToolbar} from '@stage wise/toolbar-nex t'; 

exp ort defau lt function RootLayou t({ children }: Readonly<{ chil dren: React.ReactNode }>) {  
return (  
  html lang=" en">  
    body>  
       <Stage wis eToolbar config={{ plugins: [] }}/>  
       {child ren}  
    /body>  
 </html>  
);  
}
```
#### Nuxt.j s  
Add the toolbar componen t to your `ap p.vue` file:  

```vue  
<script setup lan g="ts">  
import type { ToolbarConfig} from "@stagewi se/toolbar -vue";  
import  { St age wiseToolbar  } from "@st agew ise/toolbar- vue";  

const config : ToolbarConfig  = {  
plugins: [],  // Add custom plugins  
};  
</script>  

<tem plate>  
<div>  
<Nuxt Route Announcer />  
<Client Only>  
<Stagew isetoolbar :config ="config"/>  
</Client O  
</tem plate>
```

## 📘 Citation  
No citation provid ed