# System Description and Rationale
The system, SPU Book Finder, will be a web-based application that will facilitate the process of purchasing and selling textbooks. The resources students are currently using include a Facebook page, the SPU Bookstore, and Amazon.com. The Facebook page is an invite only group with about two-thousand members that allows users to post a short description and/or pictures of the textbooks. This style of organization is difficult to navigate and control because it is hard to search for a specific book and know the accurate availability of the book. The SPU Bookstore allows users to purchase or rent used textbooks, however, if there are none available students will inevitably have to purchase or rent the textbook at retail value. The SPU Bookstore, Amazon.com, and other websites are well organized, but lack in saving students time and money. Thus, SPU Book Finder will provide students with an organized platform where students can purchase and sell their textbooks at lower, comparable prices.

# System Scope
The following list includes the major requirements of SPU Book Finder:
- The system must provide users with a simple form to list their textbook.
- The system must allow users to search for a textbook based on keyword, course, or all available in the system.
- The system must display a list of available textbooks to users.
- The system must provide a safe method for a buyer to contact a seller.
- Initially the system will be populated with textbooks from the CS department and be readily adaptable to textbooks of other departments at Seattle Pacific University.
- The system will not perform any payment transactions on the web application.

### Context Diagram:
Below there is a context diagram for SPU Book Finder. A context (free) diagram illustrates the entities the system will come in contact with and the basic relationships between them and the system. The diagram below shows two entities and the interaction they have with SPU Book Finder. The first entity, is our team, which will populate and manage the system. The second entity, are any outside users that interact with our system. In our case, it will only be authorized students at SPU. Students at SPU will be able to list books into the system and retrieve information out of the system. The information they will get back is any available used textbook relevant to the search.
<a href="https://imgur.com/bS7bqLA"><img src="https://i.imgur.com/bS7bqLA.png" title="source: imgur.com" /></a>

# System Development Constraints
The following list includes potential constraints and solutions that may arise in the SPU Book Finder’s operation, development and usage:
- SPU Book Finder needs access to Seattle Pacific University’s class and book database.
     - Our team will mitigate this by obtaining the information off the Seattle Pacific University’s course catalog and populating the information in our own database.
- SPU Book Finder needs users to list textbooks to be successful.
     - Our team will advertise our system throughout the school by using flyers and posting on various social media platforms.
- SPU Book Finder will need resources, such as a server, to support all web application functionalities.
     - Our team will mitigate this by using free available online resources provided to students like Amazon Web Services, Awardspace, Digital Ocean, or Heroku. 
- SPU Book Finder will need to prevent fraudulent and pirated selling of textbooks.
     - Our team will mitigate this by making sure that users that sign up for our service have an email with SPU to keep outside fraudulent users outside the system. 

