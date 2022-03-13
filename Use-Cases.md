

![may project (1)](https://user-images.githubusercontent.com/79564995/158052945-b2c500a0-8083-4e0c-b440-569a2e24cd2e.png)


# Use case templates

### Name: Post in forum.

Brief description: The user posts ideas, questions etc. about a certain topic

Actors: user, admin, DB
 
Precondition: The user/admin should be logged in

Basic flow: 
1.	The user clicks on "forum", all the forum's topics are displayed. 
2.	The user clicks on a topic, which opens a sub-forum.
3.	A textbox opens, where the user should write the message body and title
4.	When the user clicks on "post", his post joins the other posts in the forum.


Exception Flows: An incorrect username and password are provided, the message has no title, the message body has less than 20 characters.

Post Conditions: New post appears in the forum.



### Name: Manage User.

Brief description: The admin manages the user requests to join the app

Actors:  Admin, Guest, DB. 

Precondition: A user filled an application to join the app

Basic flow: 
1.	The admin clicks on 'requests approval'.
2.	All the open requests opens.
3.	The admin then can decline or approve each request. 

Post Conditions: If the admin choose to approve a request, the user is added to the DB, and he receives an email about it. If the admin choose to decline a request, the guest is notified about it in the mail. 



 
### Name: Create Project.

Brief Description: The user/admin can create a new project.

Actors: User, Admin, DB.

Preconditions: The user/admin should be logged in. 

Basic Flow: The user/admin 
1.	Go to his profile page
2.	Click on 'create new project'.
3.	Fill the title, subject, location, description, progress, and photos of the project.
4.	Click on 'submit'.

Exception Flows: The title, subject, location, or description aren’t filled.

Post Conditions: A new project saved to the DB.


