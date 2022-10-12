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
* Can search events according to time, location, tags, and subject lines in general events page.

### My Events
* Can save events for quick access.

### My Clubs
%% TO DO

# Known bugs
### Navigation
* The button to open the side navigation menu currently only works on some emulators.
* Have to hook up the userId to the nave bar

### General Events Page: Display Events
* Currently there is a bug which does not let the user go back to the general events page

### General Events Page: Search Events
* The current club tag filter is not working as of right now will be fixed on next sprint.

# Database

# Authentication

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


 

# My Events Page


