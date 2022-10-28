# Features
### UI Design/Navigation
* La Tech red and La Tech blue both used as primary and secondary colors throughout the application.
* Side bar navigation menu to move through the application.
* Toolbar to describe current page to user.

### Create Events
* Authorized users can create an event detailing the subject, time, date, location, description, tags, and clubs. 
* User can review the event as a user may see it before submitting the event.

### Login System
* Allows users to log in to the application using their email and password. 
* If the account isn't in the database already, they can sign up which will authenticate their address and allow them to enter the app. 

### Database
* The database is broken into 4 collections - Events, Tags, Clubs, and Users - with users having a sub collection called favorites where users favorites events names are stored to call upon later.
* Each collection has documents within it which have Unique field names.

### Display Events
* The Display Events and Search events are on the same page. For the Display events users can see the highlights of the event (the name, start time, and location). Each event is clickable to see a more in detailed description of each event.

### Search Events
* Can search events according to subject lines in general events page and filter by tags to see certain content.

### More Info Page:
* A detailed description of an event that was clicked on in general events.
* This is the time, start date, end date, name of event, tags, what clubs are sponsoring it, and location.

# Known bugs
### Navigation
* The button to open the side navigation menu currently only works on some emulators.
* Have to hook up the userId to the nave bar



# Database
### Google Firestore
* A non-sql database that stores our info using a system of collections and documents
** Collections are similar to folders in a file system that can hold the stored data aka documents
** Documents store key values for events, clubs, users and tags in our app.
When an event is created in the app it is pushed to the database with key values into a document that is give a random and unique document id.
 

# Authentication
### Login
* Email: Text input
* Password: Text input
* Progress Bar

When an email address and password is entered, a progress bar will show up and will log in the user into the application.
If the email isn't in the database, you will receive an error message. 
You are able to go to the Sign Up page if you don't have an email registered in the database. 

### Sign Up
* Email: Text input
* Password: Text input
* Progress Bar
* Sign Up Button

This will authenticate the Email and Password and store them into the database. 
There will be a progress bar to show the user that the app is working and creating the user
After the user is created, an email will be sent to the user email to verify the user. 
The user will then be sent back to log in page to properly log in to the app. 

### Splash Screen

The splash screen will take the current user, if they are logged in they will immediately taken to the general events.
If the user isn't logged in, they will be taken to the Login Page.

# Create Events
### Basic Decisions
* Subject line: Text input
* Date line: date selection popup
* Start and End line: time selection popup
* Location line: Text input
* Description line: Text input
* Tags line: Accordion of checkboxes
* Clubs line: Accordion of checkboxes

Date and time are popups because it would lead to the least amount of confusion for the user. 
Text input for subject, location, and description because those are the most varying aspects to creating events.
Checkboxes for tags and clubs because they can choose multiples from a predetermined lists.

All inputs except the tags and clubs are required. Subject and location have a limited number of characters they can have. When a user selects submit,
they will get a message telling them what was not filled out correctly. 

The review page displays information in the way the user would see it in the more information page. This is also the final chance to make any changes to an event. 



# General Events
### Basic Decisions
* Search Bar
* Filters
* Swiper Refresh
* Recycler View of Events
* Clickable events

The Search Bar currently searches by title name only, but it works in tandem with the filter buttons so it will only search in what you filter.
The Swiper Refresh is a swipe down refresh to make sure you have the most recent events in the app.
The Recycler View of Events is a way to display all the events that are pulled from the data base.
The Clickable events is a process that makes the events in the recycler view clickable and sends you to the more information page of that event.

