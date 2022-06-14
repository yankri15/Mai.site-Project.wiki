
![Use Cases](https://user-images.githubusercontent.com/79564995/159167235-b5857441-2285-4fc0-bbe2-ed3923c3b98d.png)


# Use case templates

### 1. Post in forum.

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



### 2. Manage User.

Brief description: The admin manages the user requests to join the app

Actors:  Admin, Guest, DB. 

Precondition: A user filled an application to join the app

Basic flow: 
1.	The admin clicks on 'requests approval'.
2.	All the open requests opens.
3.	The admin then can decline or approve each request. 

Post Conditions: If the admin choose to approve a request, the user is added to the DB, and he receives an email about it. If the admin choose to decline a request, the guest is notified about it in the mail. 



 
### 3. Create Project.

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



 
### 4. Login
Brief Description: The user/admin log in to the app.

Actors: User, Admin, DB.

Basic Flow: The user/admin
1.	Go to landing page
2.	Click on 'login'.

Post Conditions: The user/admin should be logged in.



 
### 5. Manage Projects.
Brief description: The admin manages the projects in the app

Actors: Admin, , User, DB.

Precondition: A user post a project

Basic flow:
1.	The admin clicks on 'manage project'.
2.	A pop up is shown with options
3.	The admin then can manage the project (delete, update, promote)

Post Conditions: Depend on the Admin's action. if the Admin deleted the project it will be removed from feed and
DB. If he  the Admin promot the project it will be shown first on the feed screen


 
### 6. View Feed.
Brief description: The user/admin view the feed screen

Actors: Admin, , User, DB.

Precondition: The user/admin should be logged in

Basic flow:
1.	The user/admin clicks on 'Feed'.
2.	The app navigates the user to the feed screen

Post Conditions: The user/admin view the feed screen



 
### 7. View Map.
Brief description: The user/admin view the map screen

Actors: Admin, User, DB.

Precondition: The user/admin should be logged in

Basic flow:
1.	The user/admin clicks on 'Map'.
2.	The app navigates the user to the map screen

Post Conditions: The user/admin view the map screen



 
### 8. View Projects.
Brief description: The guest views the projects  screen

Actors: Guest, DB.

Precondition: None

Basic flow:
1.	The Guest  clicks on 'Projects'.
2.	The app navigates the user to the projects screen

Post Conditions: The guest  views the projects  screen



 
### 9. Manage Profile.
Brief description: The user  manages his profile page

Actors: User, DB.

Precondition: The user should be logged in

Basic flow:
1.	The user clicks on 'Profile'
2.	In the profile screen, the user clicks on 'edit'
3.	The user fills the fields that needed to update
4.	The user clicks in 'submit'

Post Conditions: The updated details are shown in the user's profile, and updated in the DB



 
### 10. Contact Us.
Brief description: Contact to the Admin

Actors: User, Guest, Admin.

Precondition: for User - The user should be logged in

Basic flow:
1.	The user/guest clicks on 'Contact us'
2.	The user/guest write title and message
3.	The user/guest clicks in 'submit'

Post Conditions: The Admin get a new message to his email



 
### 11. Pull Statistical Reports.
Brief description: Get statistical reports on the app

Actors: Guest, Admin, DB.

Precondition: None

Basic flow:
1.	The Admin /guest clicks on 'Statistics'
2.	The system pull data from the DB
3.	The data is shown in various  chart and numbers

Post Conditions: The Admin/Guest can see charts of data



 
### 12. Register
Brief Description: Guest register to the app.

Actors: Guest, Admin, DB.

Basic Flow: 
1.	Guest clicks on 'register'
2.	Guest is navigated to first registration
3.	Guest fill email and password
4.	Guest click 'continue'
5.	Guest fill details for the app
6.	Guest click 'sign me'
7.	Guest navigated to waiting screen
8.	Guest appear on admin approval screen 

Post Conditions: The guest wait to be approved by Admin. In the meantime, the guest can see the guest screens
