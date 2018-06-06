A class diagram is shown to expose the details of SPU Book Finder system. A class diagram is useful to understand our systems functionality and data requirements. Also, this helps us better understand our system’s inner dynamics. Additionally, we have included a Data Dictionary that will help understand each of the system’s class and functions.

# Class Diagram

<a href="https://imgur.com/fo3NSRw"><img src="https://i.imgur.com/fo3NSRw.png" title="source: imgur.com" /></a>

# Data Dictionary(Metadata)

### BOOK REQUIRED CLASS

<a href="https://imgur.com/2yNSpsf"><img src="https://i.imgur.com/2yNSpsf.png" title="source: imgur.com" /></a>

**Name:** Book Required
 
**Visibility:** Public
 
**Documentation:** This class is in charge of representing each required book in the system. This class will be used for identifying which book posts correspond to the required books. 
 
**Attributes:** BookID, ISBNNum, BookTitle, Edition, Author, courseNum.

BookID: ID to identify books in the database

ISBNNum: ISBN Number of the book.

BookTitle: Title of the book.

Edition: Edition of the book.

Author: Author or Authors of the book, this can be more than one.

courseNum: The course number of the course using the book

<a href="https://imgur.com/DP0Jup4"><img src="https://i.imgur.com/DP0Jup4.png" title="source: imgur.com" /></a>
  
**Operations:**

getBookID(in ISBN: Int)
 
getISBN() 

setISBN(in ISBN: Int)

getBookTitle() 

setBookTitle(in BookTitle: String) 

getAuthorName() 

setAuthor(in Author: String) 

<a href="https://imgur.com/wcRNe1Y"><img src="https://i.imgur.com/wcRNe1Y.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/Cpn35Vy"><img src="https://i.imgur.com/Cpn35Vy.png" title="source: imgur.com" /></a>

***

### BOOK TABLE CLASS

<a href="https://imgur.com/lhBrJxG"><img src="https://i.imgur.com/lhBrJxG.png" title="source: imgur.com" /></a>

**Name:** Book Table
 
**Visibility:** Public
 
**Documentation:** This class is in charge of representing each book post. This class will be used to get and store information about the book posts.
 
**Attributes:** BookID, ISBN, BookTitle, Author, Edition, Price, Description, condition, courseNum, username

BookID: ID to identify books in the database

ISBN: ISBN Number of the book.

BookTitle: Title of the book.

Author: Author or Authors of the book, this can be more than one.

Edition: Edition of the book

Price: Price of the book

Description: Description of book

Condition: Condition of book

courseNum: Course number

Username: User’s username

<a href="https://imgur.com/dnK2EyY"><img src="https://i.imgur.com/dnK2EyY.png" title="source: imgur.com" /></a>

**Operations:**

getBookID(in ISBN: Int) 

getISBN() 

getBookTitle() 

getAuthorName() 

getEdition() 

getPrice() 

getDes() 

getCondition() 

getCourseNum() 

getUserName() 

setISBN(in ISBN: Int) 

setBookTitle(in BookTitle: String) 

setAuthor(in Author: String) 

setEd(in Edition: String) 

setPrice(in price: Float) 

setDes(in des: String) 

setCond(in cond: String) 

setUser(in username: String) 

<a href="https://imgur.com/2cCi9FN"><img src="https://i.imgur.com/2cCi9FN.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/mZWZ6Oq"><img src="https://i.imgur.com/mZWZ6Oq.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/aXaxfjo"><img src="https://i.imgur.com/aXaxfjo.png" title="source: imgur.com" /></a>

***

### USER CLASS

<a href="https://imgur.com/yi2B7D7"><img src="https://i.imgur.com/yi2B7D7.png" title="source: imgur.com" /></a>

**Name:** User
 
**Visibility:** Public
 
**Documentation:** USER class will be used as a class to store user information such as the user’s username, email, and whether their account has been confirmed.
 
**Attributes**: userID, username, email, active.

userID: ID to identify users in the database

username: username of the user

email: user’s email

Edition: Edition of the book

active: Whether the user’s account has been confirmed

<a href="https://imgur.com/ZgnNN1Z"><img src="https://i.imgur.com/ZgnNN1Z.png" title="source: imgur.com" /></a>

**Operations:**

searchBook(in BookTitle: String) 

searchBook(in course: String) 

getUserName() 

getUserEmail() 

getActive() 

addPost(in title: String, ISBN: Int, author: String, price: float, description: String, cond: String) 

removePost(in bookId: int)

<a href="https://imgur.com/N0iwrd0"><img src="https://i.imgur.com/N0iwrd0.png" title="source: imgur.com" /></a>
<a href="https://imgur.com/K8gUqNV"><img src="https://i.imgur.com/K8gUqNV.png" title="source: imgur.com" /></a>

***

### COURSE CLASS

<a href="https://imgur.com/agD3QV6"><img src="https://i.imgur.com/agD3QV6.png" title="source: imgur.com" /></a>

**Name:** Course
 
**Visibility:** Public
 
**Documentation:** Course class will  allow us to store all the information for each class. This is so that we can display the books that are needed for a certain course. We also need the course name, course number and section number of the class so that we can help our users identify each class.
 
**Attributes:**

CourseID: Identifies the course

CourseTitle: Title of the course

Section: Course section

BookID: Identifies book

<a href="https://imgur.com/xCG7NLz"><img src="https://i.imgur.com/xCG7NLz.png" title="source: imgur.com" /></a>

**Operations:**

getCourseID() 

getCourseTitle() 

set CourseTitlein courseName: String) 

setSection(in section: String)

<a href="https://imgur.com/kCzHAi3"><img src="https://i.imgur.com/kCzHAi3.png" title="source: imgur.com" /></a>