<!-- Original Repository Metadata
Repository: TruthAutonomy
URL: https://github.com/TruthIntel/TruthAutonomy
Stars: 14
Language: Python
Description: An Open-Source Framework To Deploy AI Agents on Truth Social
Primary Category: Single Agent
All Categories: Single Agent
Summarized on: 2025-08-01 18:06:19
-->

# Truth Autonomy (1 ⭐)  

## �ink Repository Link  
https:// github.com/ TruthIntel / TruthAutonom y  

## 🎯 Category  
**PrimaryCategory: SingleAgent**  
- SystemsdesignedaroundasingleautonomousagentorAIentity  

## ✍️ Description  
TruthAuton omy is aPythonlibrarydesignedto streamlinesocialmediainteractionswithTruthSocial. It provides functionalities forposting, media uploading, andworkflowautomation, enablingdevelopersandAIagents to manage social media efficiently. The library includes features such as post creation, media handling, searching, pulling statuses and comments, fetching user data, and more.  

## 💡 Paper Source  
No paper sourcementioned  

## ⚙️ Method/ Approach  
The library follows a modular design, offering a set of APIs that interact with the TruthSocial platform through its RESTful API. Key methods include authentication via a bearer token, sending posts with media, searching for content, retrieving user data (e.g., followers, likes), and accessing trending information. The implementation focuses on simplicity and usability, abstracting complex API calls into easy-to-use functions.  

The core functionality revolves around the `TruthSocial` class, which serves as the main entry point for interacting with the platform. Each method corresponds to a specific API endpoint, allowing developers to perform actions like posting, searching statuses, and fetching user details. The error handling is robust, with built- in exception handling to ensure stability during API requests.  

This library is lightweight and fast, optimized for performance while maintaining clarity and ease of use.  

### 🛠️ How toUse  
To use TruthAuton om y, follow these steps:  

#### 📦 Installation  
Install via pip:  
```bash  
pip installgit+https: //github.com / TruthIntel /
TruthAutonom
y
```  

#### ✅ Initialization  
Initialize the client with a bearer	token:  
 ```python  
 from truthautonom y import TruthSocia l  

 auth_bearer ="YOUR_BEA RER_TOKEN"  
 client = TruthSoci al (auth_bear er=auth_be arer)  
 ```  

#### 👇 Posting Content  
Send a post with optional medi a:  
 ```
 response = client.sent_post(
     content="Hel lo, TruthS ocial!",
     media_files=[ "path/t o/image.jpg"],
     visib ility="pub lic"
 )
 print(response.url)
 ```  

 #### 📸 Uploading Media  
Upload a single medi a file:  
 ```

 media_response = cl ient.uplo ad_media(media_f ile="path/to/med ia.jpg")  
 print(f"Up loaded Media ID:{media_response .id}")  
 ``` 

#### 🔍 Searching  
Search for posts contain ing a keyword:  
```
 results = client.sear ch(query="n ew s", search_typ e="status es", limi t=1 0)  
 for resu lt in results.ge t("status es ", []) :  
     print(res ult["cont ent"])  
 ```  
#### 🧭 Pulling Statuses  
Fetch recent status es from a us er:  
``
 statuses = client.pul l_status es(
     username="trut huser",
     replies=Fals e,
     verbose=T rue,
     created_after=datetim e(2 02 4,1,1)
 )  
 for statu s in statuses:  
     prin t(sta tus["con tent"])  
 ``  

#### 💬 Pulling Comments  
Retrieve comments for ap ost:  
 `
 comments = client. pull_comme nts(post_id= "1 23 45 67 89 ", includ e_all=T rue, top_n um=5 0)
 for commen t in comments:  
      print(comm ent["conte nt"])  
 `  

#### ❤️ Fetching User Likes  
Get users who lik ed a post:  
 `  
 for user in cli ent.user_lik es(post_url="https://trut hsocia.l/@us er/post/ 12 34 5", include_a ll=Fals,e top_num =10):  
     pr int(u ser)  
 `   

#### 👥 Fetching Followers  
Get a user's followers:  
`
 for fol low er in client.u ser_fol lowers(user_hand le="@user ", maxim um= 50):   
     print(foll ow er)  
 ``  
#### 👁️ Fetchin g Following  
Get the list of users a user is following:  
`  
 for foll owing in client.us er_fo llowing(user_han dle="@user" , max imum=5o ):  
     pri nt(follow ing)  
`  

#### 🔎 Lookup User Info  
Get user informatio n by handle:  
`

 user_info = cli ent.look up(user_handl e="@user ")  
 print(user_info)  
```

#### 🚨 Fetch Trendin g Posts  
Get trending posts:  
'  
 trending_posts = clien t.trend ing(limi t= 1 5)  
 print(trending_po sts)  
'  

#### 😊 Simulate Rand om Interact ions  
Perform random user interac tions:  
'
 client.random_inter act ions()  
' 

## 📘 Citation  
No citation provid ed