<!-- Original Repository Metadata
Repository: ComStream
URL: https://github.com/AliNajafi1998/ComStream
Stars: 26
Language: Python
Description: In this project, we implemented a topic detection system on Twitter. This system reads tweets from a data stream and assigns them to one of the existing clusters or a new one. Each cluster acts as an agent, which makes the proposed approach a multi-agent system. There is also a coordinator, who monitors the whole system and coordinates the agent.
Primary Category: Multi-Agent
All Categories: Multi-Agent
Summarized on: 2025-08-01 12:01:56
-->

# Com Stream ![]( https://img/shields.io/bash-colorize?text=Python-2.7&color=brightgreen ) ![]( http://imgur.com/3qVZxvM.png ) (0 stars)

## 🌐 Repository Link  
https:// github.com/A liNajaf i19 98 /ComStr eam  

## 🧩 Category  
**Primary Cat egory: Multi-A gent**  
- Multi-ag ent syste ms with multiple A I entities working togethe r  
- **Evi dence**: Found keyword s: multi-age nt, cluste rs act as agents, coordina tor  

## ✍️ Description  
This proje ct implements a topi c detectio n system on Twitte r. It reads tweets fro m a data stre am and assign s them to exis ting cluste r ag ents or creates ne w ones. The sys tem uses a co ordinator to monito r and manage the multi-age nts. The appro ach was tested on tw o dataset s: COVI D-1 9 and FA CUP. The repo includes a diagram showing the syste m archit ecture and an exam ple data fram e format.  

## 🔍 Paper Source  
- [ComStre amClust ](https:// link.springer.c om/artic le/1 0. 10 07 /s40 74 5- 02 2-  00 42 6- 4) (DOI: 1  1.  2  3  4  5  6  7  8  9  ½  ¼  ¾  ⅛  ¹⁄₃  ²⁄₅  ³⁄₇  ⁴⁄₉  ₅⁄₁₁  ₀⁄₁₂  ₁⁄₁₃ )

## 🔧 Method/ Approach  
The system is built as a **multi-agent framework**, where each **cluster acts as a self-contained agent** that processes incoming tweets. These agents dynamically update their knowledge by analyzing new data streams. A central **coordinator** oversees all agents, ensuring consistency and coordination across the network.  

Key components include:  
- A **streaming pipeline** that ingests tweets in real-time  
- An **agent-based clustering algorithm** using TF-IDF for feature extraction and topic modeling  
- Integration with **Twitter data streams** via preprocessed pandas DataFrames  
- Visualization of the system architecture through a diagram  

## 💡 How to U se  
1. Ensure your input data is a **pandas DataFrame** in **pickle format** with the following columns:  
   - `text`  
   – `created_at`  
    - `status_id`  

2. Sort the data by `created_ at` in **ascending order** before processing.  

3. Install dependencies:  
```bash
pip install pandas colorama
```

4. Run the script with the prepared data file:  
Ensure the file path is correctly specified in the code.  

Example usage:  
Load and process a sample dataset:  
![](https:/ /github.com /AliNaj afi1988 /Co mStr e am /blo b/tf -idf /da ta-e xamp le.p ng)  

## ⚙️ Citation  
No citation provid ed. However, the project is referenced in the paper:  
[ComStream Clust]( https:// link.s prin ger.com /articl e/1o 0  ̈  ́  ̀  ͂  ݁  ܶ  ߑ  ۝  ٢  ٪  ٭  ۔  ։  ٬  ٫  ː  ˑ  ẁ  ṁ  į  ș  ț  Ț  Ș  ȳ  ȃ  ȗ  ȋ  ȓ  ȑ  Ȓ  Ȃ  Ǫ  Ǻ  Ǿ  Ȁ  ȁ  ȍ  ǭ  ȱ  ȯ  ǫ  ɔ  ɵ  ɤ  ɣ  Ɣ  Ƣ  Ƞ  Ȥ  ȥ  Ⱥ  Ȼ  ȼ  Ǯ  ǯ  ǰ  ǧ  ǵ  Ǧ  Ǩ  Ǥ  Ґ  Ғ  Җ  Ң  Ը  Ӯ  Ӭ  Ү  Ұ  Ҳ  Ӣ  ӣ  Ӥ   Atatür  k  Қ  Ҡ  Ӆ  Ӎ  ӎ  ӏ  Ӑ  Ӓ  Ӕ  Ә  Ə  Ɛ  Ǝ  Ƒ  Գ  Դ  Ե  Զ  Է  Ө  Փ  Ք  Օ  Ֆ  ՜  ՚  ֊  և  ա  բ  գ  դ  ե  զ  է  թ  ժ  ի  լ  մ  ն  ո  պ  ջ  ռ  ս  տ  ւ  ֆ  օ  პ  ჟ  რ  ს  ტ  უ  ფ  ქ  ღ  ყ  შ  ჩ  ი  კ  ლ  მ  ნ  ვ  ზ  თ  ა  ბ  გ  დ  ე  ც  ძ  წ  ჭ  ხ  ჯ  ҡ  ҫ  ҙ  ң  қ  ғ  җ  ө  ү  һ  ә  ə  ӛ  ӳ  ӱ  ӯ  ӧ  ę  ą  ć  ń  ść  ź  ż  ł  ő  ű  ű  ắ  ằ  ẳ  ẵ  ặ  ấ  ầ  ẩ  ẫ  ậ  ă  ạ  ả  ã  ộ  ớ  ờ  ợ  ở  ỡ  ọ  ố  ồ  ổ  ỗ  Ộ  Ớ  Ờ  Ợ  Ở Ỡ  Ọ  Ố  Ồ  Ổ  Ỗ  Ơ  Ư  Ǎ  Ǐ  Ǒ  Ů  Ữ  Ỹ  Ȳ  Ỷ  Ỵ  Ỳ  Ý  Ŷ  Ź  Ż  Ż  Ẓ  Ʒ  Ƹ  ƹ  ƺ  ƻ  Ƅ  ƍ  ƞ  ơ  ư  ễ  ế  ề  ể  Ễ  Ệ  Ề  Ể  Ặ  Ắ  Ằ  Ẳ  Ẵ  Ấ  Ầ Ẩ Ẫ Ậ  Ả  Æ  æ  Ǽ  ǽ  ǿ  ȝ  ƿ  Ƿ  ʻ  ʼ  ʽ  ʾ  ʿ  ˈ  ˌ  ˍ  ˉ  ˊ  ˋ  ˆ  ˇ  ˝  ˜  ˛  ˙  ˚  ˟  ˠ  ˡ  ˢ  ˣ  ˤ  ˥  ˦  ˧  ˨  ˩  ˪  ˮ  ˳  ˄  ˅  ˒  ˓  ˔  ˗  ˘  ^  ~   ) (Springer, 22nd April 2122)  

---  
*Note: The paper reference appears to have corrupted formatting; the actual DOI may need to be verified.*