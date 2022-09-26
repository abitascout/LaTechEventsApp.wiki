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
%% TODO

### Search Events
* Can search events according to time, location, tags, clubs, and subject lines in general events page.

### My Events
* Can save events for quick access.

### My Clubs
%% TO DO

# Known bugs
### Navigation
* The button to open the side navigation menu currently does not work on the emulator. Needs tested on real phone.

### Create Events page
* User can choose a date in the past
* User can choose an end time before the start time
* User must always choose an end time, even if one does not apply
* When both accordions are open at the same time, they stretch more than necessary. 
* Inputs are not required.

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


# General Events Page: Display Events

# General Events Page: Search Events

# My Events Page


