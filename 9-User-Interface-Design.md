The following section will describe the basic user interface layout for SPU Book Finder. The first section, will entail any user interface requirements and constraints. The requirements and constraints contain lists of essential attributes the system will have and will not have. The next section will include a window navigation diagram. A window navigation diagram consists of all the interface elements and the relationships between. The last section contains snapshots and descriptions of the main views of SPU Book Finder.

# User Interface Requirements and Constraints
SPU Book Finder, is a web application customized to SPU students. To create a web application that is the best fit for students at SPU, we had to conduct surveys and interviews with our client and other SPU students, to find out what SPU students want versus what they need.

The following are the requirements for the user interface based on interviews and surveys conducted by our team:
- Availability  
o	The system interface will be available online 24/7 except during routine maintenance.

- Organization 
	- The system will have a simple side navigation for the main features of the system (My Account, Search, Post, Delete, Message, and Support).
	- In My Account Window, it will display the information gathered of the user when they first created the account. They will be able to change only their password; the username and e-mail address fields will not be able to be edited.
	- In the Search Window, it will allow users to enter textbook credentials. Once the user hits submit either in search by keyword, course, or all, they will get a list of all available textbooks. Users will be able to click on posts to get more information on the textbook and click a button to message the user.
	- In the Post Window, it will prompt users to a form that will allow users to quickly enter the textbook credentials either by course or entering the information manually.
	- In the Delete Window, it will prompt users with a list of all their posts. This section allows them delete posts for any reason.
	- In the Message Window, it will give the user the ability to enter a user they wish to send a message to and send them a message by clicking send. 
	- In the Support Window, it will give the user the ability to get help using the application. In addition, it will give the user contact information of the team, if they have any further questions that have not been answered by visiting this window.  

- Portability 
	- The system interface will display the appropriate interface based on if the user is on a PC, mobile device, or tablet. 

- Security 
	- The system will validate the user email to check if it is an SPU email. 
	- The system will not allow for users to enter the same username, as to not confuse other users. Usernames and emails must be unique and not stored in the database.

The following are the constraints of the user interface based on interviews and surveys conducted by our team:
- The system will not be able to operate unless there are active users that have books for sale.
- The system will not allow anyone who does not have a valid SPU email to register for SPU Book Finder.
- The system will not have a chat feature, all messages will be made outside the applications, or done anonymously through the application.
- The system will only allow an administrator to add courses to the application.

# Window Navigation Diagram
<a href="https://imgur.com/EL4mHZ1"><img src="https://i.imgur.com/EL4mHZ1.png" title="source: imgur.com" /></a>

# Screen Interface Design
<a href="https://imgur.com/qDKeenE"><img src="https://i.imgur.com/qDKeenE.png" title="source: imgur.com" /></a>
Figure 0. Log in screen. Option of logging in with credentials or creating an account.

<a href="https://imgur.com/Gl62q6z"><img src="https://i.imgur.com/Gl62q6z.png" title="source: imgur.com" /></a>
Figure 1. To Create Account the user must fill out the information below. The username and email address must be unique. The email address shall only be a valid SPU email. A confirmation address with a link will be sent to the address provided. The user must confirm before being able to log in. 

<a href="https://imgur.com/pkwnwbC"><img src="https://i.imgur.com/pkwnwbC.png" title="source: imgur.com" /></a>
Figure 2. To log in to the system, the user will provide the fields above with a valid username and password.

<a href="https://imgur.com/v4CsWRx"><img src="https://i.imgur.com/v4CsWRx.png" title="source: imgur.com" /></a>
Figure 3. Once logged in, there will be a collapsible side window navigation. Depending on the user, administrative or normal user, the menu shall list navigation to the Search, Post, Delete, Message, My Account, Support, Add Course, and Log Out pages. 

<a href="https://imgur.com/DBvQSBU"><img src="https://i.imgur.com/DBvQSBU.png" title="source: imgur.com" /></a>
Figure 4. Once logged in, this is the landing page. This is also known as the Search Page. This page features three different types of searches: by keyword, course name, and displaying all.

<a href="https://imgur.com/JnySfjR"><img src="https://i.imgur.com/JnySfjR.png" title="source: imgur.com" /></a>
Figure 5. The window above shows the display of the search when any of the “Search” or “Display” buttons are pressed from Figure 4. Each book post, is seen in this accordion style. It displays: ISBN number, course number, description, condition, seller, price, and an option to message seller directly by pressing the “Message” button. 

<a href="https://imgur.com/dbynU54"><img src="https://i.imgur.com/dbynU54.png" title="source: imgur.com" /></a>
Figure 6. Window prompt when the “Message” button from Figure 5 or “Message” from the menu in Figure 3 is clicked. From field shall always be automated by the system. To, will be automated if pressed from Figure 5, but will be left blank when pressed from the menu. Subject and Message will be filled by the user. The user will click the “Send” button to send message. 

<a href="https://imgur.com/R60TpLX"><img src="https://i.imgur.com/R60TpLX.png" title="source: imgur.com" /></a>
Figure 7. Window prompt when “Post” from the menu in Figure 3 is clicked. There are two ways to post a book, either by course or entering the information manually. Above shows fields to enter a book by course. The user clicks submit to enter the book into the database. 

<a href="https://imgur.com/iKyYOGL"><img src="https://i.imgur.com/iKyYOGL.png" title="source: imgur.com" /></a>
Figure 8. Window prompt when “Post” from the menu in Figure 3 is clicked. This is the second way to post a book. Above shows fields to enter a book manually. The user clicks submit below to enter the book into the database. 

<a href="https://imgur.com/xbcR4a4"><img src="https://i.imgur.com/xbcR4a4.png" title="source: imgur.com" /></a>
Figure 9. Window prompt when “Delete” from the menu in Figure 3 is clicked. The user can delete a book by opening the drop-down menu and selecting a book. Once the book is selected, the user can click the “Delete” button to delete the book post. 

<a href="https://imgur.com/pUURoHq"><img src="https://i.imgur.com/pUURoHq.png" title="source: imgur.com" /></a>
Figure 10. Window prompt when My Account clicked in Menu. This page will allow users to change their password. Username and email address fields cannot be altered by user.

<a href="https://imgur.com/zvqfu7a"><img src="https://i.imgur.com/zvqfu7a.png" title="source: imgur.com" /></a>
Figure 11. Window prompt when Support clicked in Menu. This page offers a manual on how to use the website. It allows the user to look for common features users have trouble with and see common steps that will help them out. If the page does not help, there is contact information of our team provided. 