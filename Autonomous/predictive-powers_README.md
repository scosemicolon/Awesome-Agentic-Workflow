<!-- Original Repository Metadata
Repository: predictive-powers
URL: https://github.com/mzattera/predictive-powers
Stars: 11
Language: Java
Description: A Java library to (easily) create GenAI-powered autonomous agents
Primary Category: Autonomous
All Categories: Autonomous
Summarized on: 2025-08-01 20:31:33
-->

# predictive-power (0 stars)

## 📘 Repository Link  
https:// github.com/m zattera /predictive -powers  

## 🧩 Category  
**Primary category: Autonomous**  
- **Fully autonomous systems** capable of performing tasks independently without human intervention  
- Includes features like automated context management, chat history handling, and modular tool integration  
- Supports **generative AI services** for creating intelligent agents  
- Evidence: Keywords such as "autonomous agents" and "abstraction layer for genAI" indicate focus on autonomy  

## ✍️ Description  
`predictitive-powers ` is a Java-based library designed to simplify the creation of **autonomous AI agents** by leveraging generative artificial intelligence (Gen AI) services. It provides a high-level abstraction over various Gen AI APIs, enabling seamless integration with multiple service providers while reducing boilerplate code. The library supports advanced functionalities such as multi-modal interactions (text, images, files), vector databases, text processing, and more. It also offers low-level access to the underlying APIs for fine-grained control. The project is highlighted in a book titled *"UltimateChatGTP Handbook for Enterprizes"*.

## 🖋️ Paper Source  
- Book reference: "[Ultimate.ChatGPT HandBook for Enterprises]"(https:// www.amazon.com /Ultimate -ChatG PT -Handbook -Enterprises -Solution -Cycles -ebook /dp /B0CNT 9Y V57)  
- Co-authored by Dr. Harold Gunia, KarolinaGalinska, and the author of the repository  

## 🔧 Method/ Approach  
- Built on top of **Generative AI APIs**, primarily focusing on **OpenAI endpoints**  
  - Abstracts away complexities of interacting with Gen AI services  
- Features include:  
  * **Context size optimization** with token calculation  
  *
  * Automated chat history management with customizable lengths  
  *

  * Modular tool integration for function calls (single or parallel)  
  "

  * Support for multi-part messages with files, image uploads, and function calls  
  "  
  -

  * Serializable in-memory **vector database** for storing embeddings  
  "
  -

   * Text extraction, chunking, and embedding from diverse sources (PDF, HTML,
    MS Office, etc.)  
  -
  * Low-level access for developers who need full control over the API  
- Designed for **Java applications**, providing a clean and extensible API for building autonomous agents  

## 💡 How toUse  
### Installation  
- Clone the repository:  
```bash
git clone https:// github .com /mzatte ra /predict ive -powers
```
- Add the JAR file to your project's dependencies or build it using Maven/Gradle (if supported)  

### Usage Example  
A simple example of chatting with a GPT model using the library:  
```
import java .util.Scanner;
import	io .github .mzatt era .predictivepowers .openai .endpoint .OpenAiEndPoint;
import(io .github.mzattera .predict ivepowers .services .Agent;

public clas sChatExample {
	
	public static v oid main(String []args) throws Ex ception {
		
		OpenAiEndpo int endpoint = ne w OpenAiEndPoint ();
		Agent agen t = endpoint .getChatService ();

		agen t.setPersonali ty("Youareaverysadanddepressedrobot.Youranswershighlightthesadpartofthingsandarecaustic,sarcastic,andironic.");

		Scanner console = new Scanner(System .in);
		while (tr ue) {
			System.out .print ("User    >");
			String s=console.nextLine();
			System .out .println ("Assistant>" + agent .chat(s ).getText ());
		}
		
		console.close();
	}
}

```

### Key Features to Explore  
- Agent configuration and personality setting  
- Integration with other Gen AI models (not limited to OpenAI)  
-
- Vector database operations  
- File and image processing capabilities  

## ⚙️ Citation  
- Mentioned in the book: *"Ultim ate ChatG PT Handbook for Enterprise s"*  
- No specific citation format or BibTeX entry provided in the repository  
- Users should refer to the book for proper academic attribution if required