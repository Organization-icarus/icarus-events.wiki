## QRCodeActivity  
### Responsibilities:
Uses Camera to determine which event detail page to navigate to  
### Collaborators:
Event  

## SignUpActivity  
### Responsibilities:
Request username, email, and password from users and add them to the database  
### Collaborators:
Entrant
Admin
Organizer  

## ProfileActivity  
### Responsibilities:
Display user information

Update profile information  
### Collaborators:
Entrant
Admin
Organizer  

## SettingsActivity  
### Responsibilities:
Link to notification settings

Personal info / link to profile page

Delete profile  
### Collaborators:
Notifications
Entrant
Admin
Organizer
Profile Page  

## EntrantListActivity  
### Responsibilities:
Present a list of events

Each event links to an event details page

Filter events

Search bar to find event by event details  
### Collaborators:
Event
Entrant  

## LogInActivity  
### Responsibilities:
Present a page where a user can enter credentials to login into their account  
### Collaborators:
Entrant
Admin
Organizer  

## EntrantMapActivity  
### Responsibilities:
Display where event entrants joined the waiting list from   
### Collaborators:
Event
Organizers
Entrant  

## EventHistoryActivity 
### Responsibilities:
Present past events  
### Collaborators:
Events
Entrant  

## EventDetailsActivity 
### Responsibilities:
Join/leave waiting list

Present event details

Present Event poster

If user has registered for this event, present the status.

If user has won spot, link to registration page

If user did not win spot, link to waiting list page  
### Collaborators:
Organizer
Entrant  

## CreateEventActivity  
### Responsibilities:
Generate a QR code

Set a registration period

Enable/disable the geolocation requirement to sign up for an event

Optionally limit the number of waiting list entrants

Upload an event poster  
### Collaborators:
Event
Organizer
Entrants  

## EventListActivity 
### Responsibilities:
Stores a list of waiting list entrants for a given event  
### Collaborators:
Organizer
Event  

## RegistrationActivity 
### Responsibilities:
Let the user register for an event, if they have won the lottery

Let the user decline invitation  
### Collaborators:
Entrant
Event  

## WaitingListActivity   
### Responsibilities:
Let the user enter a waiting list for an event they didn't win the lottery for

Indicate the number of users in the waiting list  
### Collaborators:
Event
Entrant  

## Notification  
### Responsibilities:
Store message information to send to user  
### Collaborators:
Entrant

Organizer

Admin  

## Event  
### Responsibilities:
Store information about events (waiting list, schedule, organizer, QR code, poster)  
### Collaborators:
Entrant

Organizer

Admin  

## Entrant  
### Responsibilities:
Maintains information about entrant (name, email, phone number)

Stores availability information and interests  
### Collaborators:
Event

Admin

Notification  

## Admin  
### Responsibilities:
Remove events, profiles, images, and organizers

Browse events, profiles, images

Review notification logs  
### Collaborators:
Organizer

Entrant

Event

Notification  

## Organizer  
### Responsibilities:
Creates new events (QR Codes, posters)

Set event details

Get event details

Send notifications  
### Collaborators:
Admin

Entrant

Event

Notification  
