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
Edition: Edition of the book
Author: Author or Authors of the book, this can be more than one.
courseNum: The course number of the course using the book
  
**Operations:**
getBookID(in ISBN: Int) 
getISBN() 
setISBN(in ISBN: Int)
getBookTitle() 
setBookTitle(in BookTitle: String) 
getAuthorName() 
setAuthor(in Author: String) 


 
