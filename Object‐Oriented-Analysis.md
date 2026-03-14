# Object Oriented Analysis - Project Part 3 - UML Diagram
[View UML Diagram](https://github.com/Organization-icarus/icarus-events/blob/main/doc/ProjectPart3UML.pdf)

# Object Oriented Analysis - CRC cards
## CalendarSelectActivity
### Responsibilities:
Select a date to be used as the registration period start or end date
### Collaborators:
CreateEventActivity
Event

## EventManagementActivity
### Responsibilities:
Provide options to manage event properties
### Collaborators:
Event

## UpdatePosterActivity
### Responsibilities:
Change the poster image associated with a given event
### Collaborators:
Event

## SampleAttendeesActivity
### Responsibilities:
Change the number of entrants that can be selected from the waiting list
### Collaborators:
Event

## ReplaceDeclinedAttendeesActivity
### Responsibilities:
Replace attendees who have declined their offer to attend an event with a new entrant from the waiting list
### Collaborators:
Event
Entrant

## EventNotificationActivity
### Responsibilities:
Display all notifications sent to attendees for an event
### Collaborators:
Event
Notification

## SendMessageDialog
### Responsibilities:
Send a message to a specific group of entrants related to an event
### Collaborators:
Notification
Entrant
Event

## CancelConfirmDialog
### Responsibilities:
Confirm the choice for removing entrants from the waiting list
### Collaborators:
Event
Entrant

## LotteryGuidelinesDialog
### Responsibilities:
Display lottery guidelines to entrant
### Collaborators:
N/A

## AdministratorDashboardActivity  
### Responsibilities:  
Display all available events and provide an option to remove an event

Display all users and provide an option to remove a user

Display all images uploaded and provide an option to remove an image  
### Collaborators:  
Event
Entrant
Organizer

## QRCodeActivity  
### Responsibilities:
Uses Camera to determine which event detail activity to navigate to  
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

Personal info / link to profile activity

Delete profile  
### Collaborators:
Notifications
Entrant
Admin
Organizer
ProfileActivity

## EntrantListActivity  
### Responsibilities:
Present a list of events

Each event links to an event details activity

Filter events

Search bar to find event by event details  
### Collaborators:
Event
Entrant  

## LogInActivity  
### Responsibilities:
Present a activity where a user can enter credentials to login into their account  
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

If user has won spot, link to registration activity  

If user did not win spot, link to waiting list activity  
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
