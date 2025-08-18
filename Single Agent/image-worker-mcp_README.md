<!-- Original Repository Metadata
Repository: image-worker-mcp
URL: https://github.com/BoomLinkAi/image-worker-mcp
Stars: 12
Language: TypeScript
Description: Effortlessly resize, convert, optimize, and transform images with a single MCP server—then upload them directly to S3, Cloudflare R2, or Google Cloud Storage. Ideal for AI workflows, automation scripts, and developers who want seamless image handling in one tool.
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 19:17:14
-->

# @ boomlinkai / image-worker-mpc (0 stars)

## 🖼️ Repository Link  
https:// github.com / BoomLink Ai / image - worker - mcp

---

### 🏢 Category  
**Primary category**: Single Agent  
- Systems that operate around a singular autonomous agent, often focused on specific tasks like image processing  

**Additional categories**:  
- Image Processing  
- Cloud Integration  
- AI Tooling  
- Automation Workflows  

---

### 💡 Description  
@boomlink ai / image worker mcp is a lightweight, plug - and - play Model Context Protocol (**MCP**) server designed for **automated image manipulation** and cloud uploads. The tool enables developers, AI assistants, and automation pipelines to resize, convert optimize, transform, and upload images seamlessly using a variety of cloud storage services such as AWS S 3, Google GCS, and Cloudflare **R2**. The solution supports flexible inputs including local files, URLs and base6 4 encoded images, and is built to integrate smoothly with AI workflows and automation systems.

---

### 🔬 Paper Source  
No paper sources or academic references were mentioned in the documentation.

---

#### 🧠 Method / Approach  
The project implements the **Model Context protocol (MPC)**, which allows for communication between AI agents and external services. The core functionality revolves around two main tools:

1. **`resize_image`**: This function processes images by accepting inputs through `image Path`, `image Url`, or base 64 encoding. It applies transformations such as resizing, formatting, quality adjustment, rotation, and returns either a file path or a base6 four string of the processed image.

2. **upload_image**: This tool handles the uploading of images to supported cloud storage providers. It accepts parameters such as the target service (`s3`, `cloud flare`, `g cloud`), filename, folder structure, and public access settings. Credentials are managed through environment variables rather than being hard-coded.

The system leverages the **sharp** library for efficient image processing and uses **Node.js** as its runtime environment. It is designed to be easily integrated into IDEs and AI assistants via stdio support.

---

##### 🚁 How to use  
To get started, you can either install the package globally or run it directly without installation:

**Global Installation (npm):**
```bash
npm i -g boomlink ai/image-worker - mpc
# Or
yann global add boomlink.ai / imageworker - m pc
# OR
pn pm add - g boomlink . ai / imageworker - m cp
```
**Instant Use (npx):**
```
npx boomlink. ai / imagem worker - mc p
``

**Quick Start:**
Start the MCP server:
```bash 
npx bom link ai / im age worker - mp c
`` 

**Example AI Assistant Flow:**
```json 
{
  “tool_code”: “use_mpc_tool”,
  “tools_name”: “resize_image”,
   “server_name”: ”image-worker”,
    “arguments”: {
        “imageUrl”: “https:// example.com / original.jpg”,
         “width”: 8 00, 
          “format”: “webp”, 
           “outputPath”: “./ resized_image.web p”
       }
   }
```

```json  
{
  'tool_code': 'use_mcc_tool',
  'tools_name': 'upload_image',
  "ser ver name": "imag e-worker",
   "arguments" : {
     "image Path": "./ resized_image. webp",
     "service ": "s 3",
     “filename”: “my - optimized - image”,
     “folder”: “website - assets”
   }
}
``` 

**Configuration:**
For integration with various IDEs (e.g., Cursor, VS Code, Z ed), configuration files are added to respective directories, specifying the command and arguments for launching the MCP service.

**Environment Setup:**
Set up environment variables for your preferred cloud provider:
- **AWS S 2**:
  ```bash
  export AWS_ACCESS KEY ID = xxx
  ...
  ```
- **Cloudflare**:
``` bash
export CL OUD FLARE_R 2_ACCESS KEY_ID = xxx 
...
```
- **Google Cloud**:
```
export GCLO UD_PROJECT_ID = xx x
...
``

---

#### ✅ Citation  
No citation was provided in the repository documentation.

--- 

This project serves as a robust utility for developers and AI systems requiring streamlined image processing capabilities within automation workflows.