This Section outlines the hardware and software that are necessary for operating our system and gives an initial security plan. There will be an Architecture Overview Diagram showing what kind of hardware and software will be used in our system and how they interact with each other.

SPU Book Finder will be a web-based interface, so the client device will be hosting the presentation logic of the web service and the web server will manage the data processing service.

# System Architecture
SPU Book Finder will have a three-tier client server structure, in which the application server partitions tasks between the providers of the data service and service requesters. The students will use their device to request the server’s data and get the results during their communication sessions with the server. The presentation tier translates the tasks and results to something the users can understand. The applications layer processes commands and make logical decisions. It also moves and process data between the two other layers. Whenever the user makes a request, the information in the data access layer will pass the requested information back to the application layer for processing and eventually back to the user. 
<a href="https://imgur.com/arjTlJC"><img src="https://i.imgur.com/arjTlJC.png" title="source: imgur.com" /></a>

# Hardware Environment
Database, Web Application Servers must be purchased to store book inventory data and application logic. One main database server and one main web application server will include both database and application logic and should be present. The requirements of Client device vary, but the recommended hardware is at least a 1.7 GHZ dual Core with 2 GB RAM.

# Software Environment
The SPU Book Finder system requires an internet browser that supports websites coded using HTML5, CSS, JavaScript and PHP. Any modern operating system that supports one of the following internet browsers will enable a user to run the system. The supported browsers are Safari 4 or newer, Firefox 3.5 or newer, Google Chrome, and Internet Explorer 9 or newer. These browsers are capable of supporting the system without additional cost.

# System Security
SPU Book Finder will only be accessible to authorized users, because the current version is open to the students at Seattle Pacific University only. Thus, authenticating user identity is crucial for the security of the system. Besides, to lower the risk of fraud and hacking, there will be no online payment option in the current version. Buyers and sellers will process payment outside of our system.

# Development Environment
SPU Book Finder will be programmed in HTML5, CSS, JavaScript and PHP. All codes will be processed in sublime and Notepad++. Github Student Package will also be used during the development process. In addition, AwardSpace is used as the hosting provider. PHPMyAdmin is also used as the platform to create and update the database. 
