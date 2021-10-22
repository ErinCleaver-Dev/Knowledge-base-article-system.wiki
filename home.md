
<link rel="stylesheet" type="text/css" href="style.css">


<h1 align="center" border-bottom="none">Knowledge base article system:</h1>
<h2 align="center">version 0.0.03.65</h2>
<h2 align="center">last updated 10-16-21</h2>
<h2 align="center">_Goal and Vision_</h2>
<p align="center">We would like to build a Knowledge Base Article Database System (KBA) for users or visitors to create knowledge articles for sharing and helping people who look for information.
</p>
<h2 align="center">_Team Member_</h2>
<p align="center">Erin, Jimmy</p>
<h2 align="center">_Tools_</h2>
<p>Technologies: React, firebase, mongoDB altas, reduct, GitHub, Balsamiq(or other), Express(node), figma
</p>
<p>
Deployment tool: Vercel
</p>
<h3 align="center">--------------------Frontend------------------</h3>
<h3 align="center">_Pages_</h3>

**Nav-bar:** {
Before login: SignUp, Login, Home
After login: Home, logout
}

**Home side-bar:** {
Profile, Users Articles, Create Article, Saved Articles, Comment History, View History, feedBack/Supp
}

**Home page:**
* List categories for the user to select. (Searching box, category, popular articles)
* Will list the top 10 knowledge articles.  

**Sign Up Page:** (firebase)
* Register local profile 
* Register google profile.  

**Login Page:** (firebase)
* Google login
* Login with username and password
* Forgot password link - Self-service portal - password changes -Yes

**Home - Profile page:** 
* Update password.
* Update profile information.
* shows profile information.
* Link with Google

**Home - Users' Articles page:**
* shows saved articles.

**Home - Create Article page:** (would it allow to upload pics?)
* Lets a logged in user create a new article and submit it.

**Home - SavedArticles page:**
* Show user's saved articles.

**Home - Comment History page: **
* show any activity from user's comments.

**Home - View History page:**
* show the user article views history.

**Home- FeedBack/Supp**
* show FebBack form and Support Contact ways.
* create gmail account for kba
* turn off 2fa
* turn on less secure app
* use nodemailer

** Edit Article page **
* Owner of the article can edit on it.

** View Article page **
* What would user see when they view articles.

** Search - Page **
** Category - Page **



* (backend)

**View Article page:**
* List author of the Article.
* Lets the user leave a comment if logged in.  
* Let the user like the article.  
* let user report the issue and flag (flag report submit form in the front end)
* if logged in and they have created the article they will see the edit button.

**Edit Article page:** (the Edit button would only allow for the user wod created that article)
* Let the creator of the article edit and update the article.  
* Let them transfer access to someone else or grant them access.
* Let them delete their own articles. 

<h2 align="center">--------------------Backend--------------------</h2>

<h3>Backend Models:</h3>

**User Model:**  (This is my Idea: because we would use Google login, so we can use Firebase for email, and google login in the frontend for authentication. After authentication succeeds, we would using firebase UserID or other information to store them inside MongoDB. (Firebase for frontend authentication, and MongoDB for backend verification, creation and accessing MongoDB database)
* Mongoose id
* email: email address
* First name: string
* Last name: string
* UID: string

**Article model:** 
* Mongoose id
* Published Date: DateTime
* Last_Revised Date: DateTime
* User_id :{types, ref}
* Title - string
* Category - string
* Key terms - array of strings 
* video - array of string
* post_content - array of strings(should it be a chunck of long string)?
* likes - number

**User_response model:**
* Mongoose id
* userResponse_type: [‘Issue’, ‘Comments’]
* post_content - String
* comment_id: {
        type: schema.Types.ObjectId,
        ref: 'User_response'
}
* Article_id:{
        type: Schema.Types.ObjectId,
        ref: 'Article'
    }
* user_id: {
        type: Schema.Types.ObjectId,
        ref: 'User'
    }

user_history model:
* Mongoose id
* history_type : [‘view article’, ‘save article’, 'feedback',‘login_tries’];
* Object_ID: {type: Schema.Types.ObjectId}
* Date: DateTime 

Likes model:
* mongoose id
* user id: {
        type: Schema.Types.ObjectId,
        ref: 'user'
    }
* Article id: {
        type: Schema.Types.ObjectId,
        ref: 'user'
    }
* liked: Boolean

<h3>_Services_</h3>
**Article Services:**
* getAll
* create
* getOneById
* getPosts 


<h3>_API_</h3>
**User api:**
* registerUser - post 
* loginUser - post
* updateUser - post 

**Article api:**
* createNewPost - post 
* editPost - post 
* viewOnePost - get 
* viewAllPost - get
* searchPost - get
* article-history api


* getComments - Get

**User_response api:**
* createfeedBack - Post
* editComment -Post
* displayComment - Post

<h2 align="center">Features:</h2>
**Knowledge Database:**
* Ability to search for article
* Ability to access articles based on category.  
* Ability to click on articles.
* suggested article or keywords

**Knowledge article:**
* Details steps of the process.
* Video showing users how to perform the process.
* Search terms to allow users to pull up the article.
* Category that the article is under.  
* flag system for knowledge base content or any issues. 
* Add a like system.  Keep track of likes within the system.  

**Creation of new articles:**
* Link to YouTube video and show it in the article.
* Ability to rich text format 
* Save articles to the database.  

**Login:**
* Authentication required to create new articles.  
* Authentication required to leave comments on articles
* Only the creator of an article can edit it.

The following are ideas that i come up with after i google, but i do not know if that is doable or not
* a database for public use and some only available for login-users! - Yes
* Develop a template for your articles with designated sections to fill in, so that authors include the right information. - Yes
* Link-related articles to show relationships and help users find all the information they need to solve their problems. - 
* Chat system to help find the articles
* knowledge management system surfaces information throughout the organization, across teams and geographies. (what does this knowledge database server for?
* Search engine and content management should be intuitive, so users or agents would actively to use the KBD - Yes
* FeedBack system and some analytics to improve our KBD system - Yes
* Community forum - like reddit or stack -Maybe
* search history page - Yes
* usage analytics or change language - Maybe




