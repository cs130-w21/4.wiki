# Network User Manual
## UCLA CS 130 - Winter 2021


### Overview
Network is our web application created for our capstone project. It was done using a React JS frontend, a Node JS backend, and a MongoDB database. You can view the application at: [Network - A Personal Network Tracker](https://my-personal-network.herokuapp.com/). However, before you go, it might be helpful to read this manual to have an idea of what our application does, and how you can use it. This manual will serve as a guide in case of confusion while perusing our application.

#### Registering as a new user
Upon landing on the application (use the hyperlink above), you have the option to log in or register as a new user. If you have used the application before you can skip this step. As a new user you can sign up by clicking the ```Create New Account``` button. Once clicked, a modal will appear that allows for you to enter your first name, last name, email, desired username, and desired password; all fields must be filled. After you register then you will be allowed to 

Landing page | Sign up
--------       | --------
<img src="https://github.com/cs130-w21/4/blob/master/manual_screenshots/new_user_login.png"> | <img src="https://github.com/cs130-w21/4/blob/master/manual_screenshots/new_user_signup.png"><br>

#### Logging in
Upon landing on the application (use the hyperlink above), you have the option to log in or register as a new user. If you are a registered user, then you can enter your login credentials (username, password) and either click the ```Submit``` button or press the ```enter``` key on your keyboard. Once your login credentials are verified you will be routed to a loading page while your saved contacts are being fetched. The homepage will appear soon after, thus allowing you access to your personal network.

#### The homepage
From here you are able add a contact, change how you view your contacts, filter your contacts, modify a contact, delete a contact, and sign out. Continue reading to learn more about what you can do in the application.

<img src="https://github.com/cs130-w21/4/blob/master/manual_screenshots/homepage.png">

#### Adding a new contact
When you wish to add a new contact, you can do so by clicking the ```Add Contact``` button. Once clicked a pop-up modal will appear that has various input fields for the contact you want to add. Note: you do not need to fill all fields, only fill in what you want; we assume the user will update the information later or only wants to basic information on people within their personal network. After filling in the information you have on the contact, click the ```Save Contact``` button. This sends the "add" request to our database. If the add was successful then you will get an alert that says "New contact added to your network!". To close the alert and get back to the homepage click ```OK```.
Click add contact | Add contact clicked
--------       | --------
<img src="https://github.com/cs130-w21/4/blob/master/manual_screenshots/add_contact_1.png"> | <img src="https://github.com/cs130-w21/4/blob/master/manual_screenshots/click_add_contact.png"><br>

Click save changes | Successful add
--------       | --------
<img src="https://github.com/cs130-w21/4/blob/master/manual_screenshots/click_save_changes.png"> | <img src="https://github.com/cs130-w21/4/blob/master/manual_screenshots/good_add.png"><br>

#### Modifying a contact
When you wish to edit the information you have on a contact, you can do so by first clicking on the contact you wish to change. This will expand the contact which allows you to start the editing process, to actually start the process click the pencil icon and you will enter editing mode.


Expand a contact | Click pencil icon
--------       | --------
insert image here | insert image here

Change contact info | Save your changes
--------       | --------
insert image here | insert image here

#### Deleting a contact
If it's time to burn bridges, or you and a specific contact are drifting apart, then feel free to remove any contact you desire. You can do so by first clicking on the contact you wish to delete. This will expand the contact which allows you to click the trashcan icon to delete it. Note: you cannot retrieve the contacts you delete, make sure you are deleting the correct contact.

Expand a contact | Click trashcan icon
--------       | --------
insert image here | insert image here

Delete contact | The contact is no more
--------       | --------
insert image here | insert image here

#### Viewing your contacts
When it comes to viewing your contacts, you have options. You can sort your contacts in alphabetical or reverse alphabetical order by their names (first or last), role, company. The first viewing option we will show you is the grid versus list format viewing of contacts. Upon your entrance into the application you will see the default method of viewing your contact is in list format. However, should you wish to change that you can click the ```Grid Format``` button to swap over to grid view. To switch back simply click the ```List Format``` button, and the contacts will be displayed in list format.

Click grid format | Grid format active
--------       | --------
<img src="https://github.com/cs130-w21/4/blob/master/manual_screenshots/grid_format_1.png"> | <img src="https://github.com/cs130-w21/4/blob/master/manual_screenshots/grid_format_clicked.png"><br>

Click list format | List format active
--------       | --------
<img src="https://github.com/cs130-w21/4/blob/master/manual_screenshots/list_format_1.png"> | <img src="https://github.com/cs130-w21/4/blob/master/manual_screenshots/list_format_clicked.png">

The second viewing option we will show you is the "Order By" format viewing of contacts. Upon your entrance into the application you will see the default order of your contacts is alphabetical order according to the contacts' first name. To change the order, click the ```Order By``` button. This is open a drop-down menu where you can choose how you want to sort; you can choose to sort by first name, last name, role, and company in alphabetical or reverse alphabetical order. 

Click Order by | Order by clicked
--------       | --------
<img src="https://github.com/cs130-w21/4/blob/master/manual_screenshots/click_sort_by.png"> | <img src="https://github.com/cs130-w21/4/blob/master/manual_screenshots/click_sort_by_2.png">

Order by results | Order by results (2)
--------       | --------
insert image here | insert image here


#### Filtering your contacts
When you don't feel like scrolling through all your contacts you can quickly bypass the struggle by using the search bar. The search bar dynamically updates the contacts listed to align with your search term. This allows you to find a specific contact or find contacts that have a specific role, name, company, etc. 

Search bar | Search results
--------       | --------
insert image here | insert image here

#### Logging out
When you're done viewing, modifying, and adding to your personal network you can easily click the ```Sign Out``` button which takes you back to the login page. 

Click sign out | Back to the drawing board
--------       | --------
<img src="https://github.com/cs130-w21/4/blob/master/manual_screenshots/logout_1.png"> | <img src="https://github.com/cs130-w21/4/blob/master/manual_screenshots/logout_2.png">



### Code Authors:
Erynn Phan<br/>
Gabriella Long<br/>
Kian Nizrad<br/>
Matt Dalton<br/>
Saumya Dedhia<br/>
Summer Farren



