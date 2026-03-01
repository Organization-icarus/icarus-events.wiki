# Meeting Minutes 2/5/2026 (Ben Hall)

**CMPUT 301 Team Icarus Meeting Notes 2/5/2026**

### Overview

TA will grade all work

Attendance to all meetings is mandatory, inform TA ahead of time if unavailable

Team members should inform TA about work done within the previous week

Send any question to TA via email (may take 1 - 2 days to reply, follow up after 2 days)

Mimic format of previous projects for each deliverable

TA will check each line of a deliverable to determine mark deductions

### Project Part 2 Discussion

Created Kanban project in repository

#### 1.

All user stories go into the product backlog, create issue for each user story (there are 44, one issue per story)
Format: UserId, Description, story points, risk factor

story points = how much work a user story will require (assign based on Fibonacci sequence)

Greek number = risk factor (how risky implementing the feature will be/how many bugs it may introduce)

#### 2.

Look at story board sequence example

Start designing UI for the app (based on user stories)

Story board sequence outlines how the app is traversed. FIGMA (recommended)

#### 3.

create CRC cards that outline expected classes for the project

can always make changes if things change during development

#### 4.

Links to all the deliverables will be stored as links in the GitHub

NO EXTERNAL LINKS (NO FIGMA LINK, convert to pdf)

use meeting minutes template provided.

part 2 meeting minutes are used as practice
part 3 and part 4 meeting minutes will be counted towards grade as 'sprint planning'

if any teammate does not collaborate they may receive a deduction (make sure to distribute work evenly)

peer review forms will be submitted for part 2 to see contribution

git hub commits will be monitored

### Project Part 3 & 4

must finish half of each user story for part 3 and part 4

can select which user stories to do for each part

# Meeting Minutes 2/12/2026 (Alex Alves)

Name call, everyone gives progress updates, potential issues.
	What we are expecting to complete in the next week.

Ben Hall:
	Both Bens doing CRC cards. So far progress looking good.
	
- [ ] Tip for CRC cards, make sure to markdown file, change excel into markdown file (preferred way) or convert to pdf if running out of time. CANT BE A LINK TO A CHANGEABLE FILE.
- [ ] Include link to finalized file with pdf link under submission.

Alex: 
- [ ] UI mockups are separate from storyboard sequences (set up all screens and give major purposes, with different names, name in the style of blank blank activity, like HomeActivity). (Unified naming convention)
- [ ] Follow up with TA over reading week for feedback
- [ ] Storyboard sequence, make sure that we mark all user stories, shows which user story is involved with each sequence, ALL USER STORIES MUST BE INCLUDED in storyboard sequence.
- [ ] Convert Everything into PNG files and upload into wiki(separate page).

Kito showing user stories notes:
	(Cant Hear :() )

To conclude, by the deadline, need to see that the wiki page has been set up. Separate pages for each section listed below.

1: Product Backlog

2: Seperatepage/Storyboard/UI PNG images pasted directly in

3: OOA section in markdown file (new page in wiki)

4: Section, upload meeting minutes. (Notes like these)


Double check format with TA before submission.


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

# Meeting Minutes 2/5/2026 (Benjamin Hall)

## Deliverable 1. Addressing Feedback
- Complete feedback on project part 2 will be received by next Tuesday
- Go over all of the feedback (ask for clarification, give an explanation on why you did not implement something, or correct based on feedback)

## Deliverable 2. Code Base of Prototype
- Finish at least 23 of the user stories
- Can change which user stories to do in part 2 if necessary

## Deliverable 3. Code Documentation
- For every javaclass, give *class comments*, and *method comments* in Javadoc format, and generate the javadocs.

## Deliverable 4. Test Cases
- Generate test cases for each user story that we have completed (can merge multiple user stories into one test)
- Write comments on which user stories each test is checking

## Deliverable 5. Object-Oriented Design
- Create UML class diagram for the project.
- including details on key attributes and methods
- Only need to include classes that were implemented in part 3
- Ensure UML class diagram has notes (for clarification, etc.)

## Deliverable 6. Product Backlog
- Update product backlog as necessary
- Show which user stories have been completed
- Can change labels for stories if needed

## Deliverable 7. User Interface Mockups and Storyboard Sequences
- Update these diagrams as appropriate
- If something is changed during development, reflect these changes in the mockups and storyboard sequences (matches the app)

## Deliverable 8. Sprint Planning and Reviews
- Meeting minutes
- Track who has done what (in detail)

## Deliverable 9. Demonstration
- After the part 3 deadline, we will demo the app to the TA during the team meeting (PART 3 DEADLINE: MARCH 13th, DEMO DATE: MARCH 19th)
- Can change code between deadline and demo date

## Deliverable 10. Tool Use
- TA inspects GitHub repository
- Checking who has made what commits, if there is interaction between teams in the github
- Can deduct individual marks from team members if deemed necessary
- Everyone makes as many commits as possible; don't just have two or three large commits. (At least 10 commits)
- Write meaningful commit messages, pull request titles, and pull request descriptions
- Create a branch for each user story. Ideally, by the project deadline, there is only one main branch.

## TA EXPECTATIONS FOR NEXT WEEK
- Empty project created inside the repository
- Project is linked to Firebase
- Unify the coding conventions (naming)
- 3 XMl files: colours.xml (unifies colours for app UI, no more than 5), font.xml (decide which font to use in the app), fontsize.xml (define sizes for heading, subheading, text, etc.)

# Meeting Minutes March 1

## Agenda
Items to address:
- Our GitHub workflow (when to branch, who merges, etc)
- Our coding conventions
  - Line length
  - Variable naming
  - Commenting
  - Javadoc template
- Distributing the work
  - Choose 2 project leads for tasks like scheduling, handling merges, etc
  - What we each want to specialize on
  - Making color xml files
  - Linking the project to Firebase
  - Creating an empty project

## Minutes

- Roles:
  - Alex: UI, testing, consistency, formatting, and ensuring our work meets deliverable requirements, code 
  - Ben H: UML, database management, testing, code
  - Ben S*: UML, merge requests, code
  - Bradley*: UI, consistency, formatting, and ensuring our work meets deliverable requirements, code
  - Kito*: Product backlog, assigning work, database management, merge requests, code  
  - Yifan*: UI, merge requests, code


