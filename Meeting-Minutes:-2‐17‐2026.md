# External Meeting Minutes 02/17/2026: Proposed Pages for UI mockups (Bradley Bravender, Alex Alves, Yifan Jiao)

## Login
- Link to sign up page

## Sign up \*Alex\*
- Request a username, email, and password

## Profile \*Alex\*
- Provide/update profile details (name, email, etc) (01.02.01, 01.02.02)
- *administrators*: present a profile delete button (03.02.01, 03.07.01)

## QR Code Page \*Bradley\*
- Links to your camera to determine which Event Details Page to navigate to (01.06.01)
- Accessible from the Event List page

## Event List Page \*Alex\*
- Present a list of events (01.01.03)
- Each event links to an event details page
- Filter events (01.01.04)
- Link to the QR code page

## Registered Events \*Alex\*
- Present past events (01.02.03)
- Present current events the user is participating in

## Event Details Page \*Yifan\*
- Join/leave waiting list (01.01.01, 01.01.02)
- Present event details
- Present event poster (02.04.01)
- If the user has signed up for this event, present the status (TBD, won a spot, didn't win a spot)
- If the user won a spot, link to a registration page
- If the user didn't win a spot, link to a waiting list page (01.05.01)
- Allow the user to sign up for the event (01.06.02)
- *administrators*: present a button to view all notifications sent (03.08.01)
- *administrators*: present an event delete button (03.01.01).
- *administrators*: Link to the organizer profile

## Event Notifications \*Bradley\*
- *administrator* Presents all notifications specific to an event

## Registration Page \*Bradley\*
- Let the user register for an event they won the lottery for (01.05.02)
- Let the user decline the invitation (01.05.03)

## Waiting List Page \*Bradley\*
- Let the user enter a waiting list for an event they didn't win the lottery for (01.05.01)
- Indicate the number of users in the waiting list (01.05.04)

## Lottery Guidelines \*Bradley\*
- Presented as an Alert Dialog instead of its own screen
- Informs the user about the lottery guidelines (01.05.05)

## Create Event \*Alex\*
- Generate a QR code (02.01.01)
- Set a registration period (02.01.04)
- Enable/disable the geolocation requirement to sign up for an event (02.02.03)
- Optionally limit the number of waiting list entrants (02.03.01)
- Upload an event poster (02.04.01)

## Event Management (Organizer View) \*Alex\*
- Link to a list of entrants
- Update the event poster (02.04.02)
- Sample attendees from the entrant list (02.05.02)
- Draw to replace applicants who reject the invite (02.05.03)

## Entrant List Page/Yifan/
- Stores a list of entrants that can be filtered by the following statuses:
  - Waiting list entrants for a given event (02.02.01)
  - Chosen entrants who are invited to apply (02.06.01)
  - Canceled entrants (02.06.02)
  - Final entrants (02.06.03)
- Allow entrants to be cancelled (02.06.04)
- Export entrants in the currently filtered list in CSV format (02.06.05)
- Send messages to entrants in the currently filtered list (02.07.01, 02.07.02, 02.07.03)

## Entrant Map Page/Yifan/
- Display where event entrants joined the waiting list from (02.02.02)

## Settings \*Alex\*
- Link to notifications settings
- Personal info / link to profile page
- Delete profile (01.02.04)

## Notification settings \*Alex\* MERGED INTO SETTINGS
- Notify/mute when the user wins/loses the lottery (01.04.01, 01.04.02)
- Notify/mute notifications from organizers (01.04.03)
 
## Administrator Dashboard \*Alex\*
- Accessible to the administrator from the home page
- Present a ListView that can present a list of either events, profiles, or images (03.04.01, 03.05.01)
- When either an event or profile is selected, take the admin to the corresponding event or profile page with an admin-specific 'remove' button (03.01.01, 03.02.01, 03.07.01). Alternatively, have two buttons at the top of the ListView: 'view details', and 'delete'.
- Have a delete button on the image ListView to delete the image 
- When deleting an image, in reality, replace the image with a blank image (03.03.01, 03.06.01)