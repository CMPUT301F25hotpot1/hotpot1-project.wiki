# Object-Oriented Programming

## UML Diagram

![hotpot1-project drawio](https://github.com/user-attachments/assets/e2021c97-b240-414a-89e1-7308fba09e6c)

---

## CRC Cards

### UserBrowseScreen
**Responsibilities:** Show available events to join, search & filter events, allow user to join waiting lists, allow QR Code scan.  
**Collaborators:** FirebaseEventRepository, SearchFilter, WaitingList, FeedbackAlert  

### UserSearchResultsScreen
**Responsibilities:** Show matching events and amount of results, allow user to filter searched events, allow user to join waiting lists.   
**Collaborators:** FireBaseEventRepository, SearchFilter  

### UserMyEventsScreen
**Responsibilities:** Show all joined events, show all created events, allow user to create, manage and edit created events, allow user to leave waiting list, allow user to sign up and decline event invites.  
**Collaborators:** FireBaseEventRepository, RegistrationRepository, WaitingList, NotificationCenter, DialogManager, UserProfile.  

### UserNotificationsScreen
**Responsibilities:** List notifications, allow users to sign up & decline invitations, allow user to mute/unmute all notifications or some notifications from organizers/admin.  
**Collaborators:** NotificationCenter, RegistrationRepository, FeedbackAlert

### UserCreateProfileScreen
**Responsibilities:** Allow user to create profile by providing name, email, phone (optional), device ID consent, upload user info to the database.  
**Collaborators:** UserProfile, FormValidator, PermissionManager, FeedbackAlert

### UserProfileScreen
**Responsibilities:** Show profile info, allow user to edit/delete profile, allow user to swap to admin view if user is also an admin.  
**Collaborators:** UserProfile, DialogManager, FeedbackAlert

### UserEditProfileScreen
**Responsibilities:** Allow user to input info to edit, update profile info on database.  
**Collaborators:** UserProfile, Form Validator, FeedbackAlert

### EventDetailsScreen
**Responsibilities:** Show event poster, description, date & time, location, capacity & waiting list count, allow user to join waiting list if it's still open.  
**Collaborators:** FirebaseEventRepository, RegistrationRepository, WaitingList, NotificationCenter, FeedbackAlert, DialogManager

### UserCreateEventScreen
**Responsibilities:** Allow user to create event by providing title, description, date & time, registration window, capacity (optional), price, event poster, geolocation (optional), generate a QR code when the event is created, upload event to the database.  
**Collaborators:** FirebaseEventRepository, MediaUploader, GeoService, PermissionManager, FormValidator, FeedbackAlert, QRGenerator, QRCodeManager  

### UserEditEventScreen
**Responsibilities:** Allow user to edit event's title, description, date & time, registration window, capacity (optional), price, event poster, geolocation (optional), update the event to the database.  
**Collaborators:** FirebaseEventRepository, MediaUploader, GeoService, PermissionManager, FormValidator, FeedbackAlert

### UserManageEventScreen (Event Dashboard)
**Responsibilities:** Allow user to view a list of all entrants in a waiting list, Chosen users, signed-Up users, cancelled users; manage entrant status; allow user to perform to draw winners, send notifications, export CSV, view QR Code view map based on entrants' geolocation, cancel entrants.  
**Collaborators:** LotteryEngine, NotificationCenter, CSVExporter,
QRCodeManager, MapService, DialogManager, FeedbackAlert

### AdminEventsScreen
**Responsibilities:** Allow admin to browse & search events, remove events, view images.  
**Collaborators:** FirebaseEventRepository, DialogManager, FeedbackAlert

### AdminUsersScreen
**Responsibilities:** Allow admin to browse & search users, remove user.  
**Collaborators:** UserProfile, DialogManager, FeedbackAlert

### AdminImagesScreen
**Responsibilities:** Allow admin to browse & search images, delete images.  
**Collaborators:** ImageRepository, DialogManager, FeedbackAlert

### AdminNotificationsLogScreen
**Responsibilities:** show all notifications log for auditing.  
**Collaborators:** NotificationCenter

### AdminProfileScreen
**Responsibilities:** Show profile info; allow admin to swap to user view.  
**Collaborators:** UserProfile, DialogManager, UserProfileScreen

### OrganizerViewMapSheet (Map)
**Responsibilities:** show map and user locations for the event.  
**Collaborators:** MapService, FirebaseEventRepository

### DraftsMyEventsScreen
**Responsibilities:** prototype of organizer list with View/Edit/Delete.  
**Collaborators:** UserProfile, FirebaseEventRepository, DialogManager

### ViewImageSheet
**Responsibilities:** Show image, allow admins to delete images.  
**Collaborators:** ImageRepository, FeedbackAlert, DialogManager

### OrganizerViewQRCodeSheet
**Responsibilities:** Show QR code; allow user to export QR code as PNG.  
**Collaborators:** QRCodeManager, PNGExporter, FirebaseEventRepository, FeedbackAlert

### UserSendNotificationsDialog (Group)
**Responsibilities:** Allow user to choose an event's recipient group (Waiting List, Chosen Entrants, Cancelled Entrants, Signed Up Entrants) and compose a message; send message to chosen recipient group.  
**Collaborators:** NotificationCenter, RecipientTargetingSpec, FeedbackAlert

### UserSendNotificationsDialog (Single)
**Responsibilities:** Allow user to send message to a specific entrant; send message to chosen entrant.  
**Collaborators:** NotificationCenter, FeedbackAlert

### RemoveDialog
**Responsibilities:** Allow admin to confirm or cancel a removal of an event, image or user; delete targeted event, image or user.  
**Collaborators:** ImageRepository, FirebaseEventRepository, UserProfile, DialogManager caller (varies), FeedbackAlert

### UserDrawWinnersDialog
**Responsibilities:** Allow user to draw winners by filling capacity or specify amount of entrants; validate the draw; draw winners.  
**Collaborators:** LotteryEngine, CapacityPolicy, Event, WaitingList, FeedbackAlert

### UserDeleteProfileDialog
**Responsibilities:** Allow user to confirm or cancel profile deletion; delete profile.  
**Collaborators:** UserProfile, FeedbackAlert

### UserCancelEntrantDialog
**Responsibilities:** Allow user to confirm or cancel the cancellation of an entrant; cancel an entrant.  
**Collaborators:** RegistrationRepository, FeedbackAlert

### SuccessAlert
**Responsibilities:** Display a standardized success banner (e.g., Export Successful).  
**Collaborators:** CSVExporter, PNGExporter, LotteryEngine, NotificationCenter

### Class: FailureAlert
**Responsibilities:** Display a standardized failure banner.  
**Collaborators:** UserProfile, FeedbackAlert

### UserNavigation
**Responsibilities:** Display navigation menu for users (Browse / My Events / Notifications / Profile).  
**Collaborators:** TabNavigator, UserMyEventsScreen, UserNotificationsScreen, UserProfilesScreen

### AdminNavigation
**Responsibilities:** Display navigation menu for admins (Events / Users / Images / Admin).  
**Collaborators:** TabNavigator, AdminEventsScreen, AdminUsersScreen, AdminImagesScreen, AdminProfileScreen

### EventCardComponent
**Responsibilities:** Display an event cell with title, date & time, mini event poster, registration status and applicable CTAs (join waiting list, leave waititng list, edit info/manage, sign up/decline, view image/delete).  
**Collaborators:** Event

### EventFilterComponent
**Responsibilities:** Allow user to filter events (specify types and date range, waiting list status, toggle geolocation).  
**Collaborators:** SearchFilter, GeoService

### Registration
**Responsibilities:** Represent the registration status between an user and an event.  
**Collaborators:** RegistrationRepository

### RegistrationRepository
**Responsibilities:** Handle registration-related queries (create, read, update, and delete, listening, populate data).  
**Collaborators:** Registration, Event

### Event
**Responsibilities:** Populate a query into local data for ease of adapting events into list.  
**Collaborators:** EventRepository

### FirebaseEventRepository
**Responsibilities:** Handle event-related queries (create, read, update, and delete, listening, populate data).  
**Collaborators:** Event, SearchFilter

### Notification
**Responsibilities:** Contains the message and the notification type.  
**Collaborators:** NotificationCenter

### NotificationCenter
**Responsibilities:** Send & log notifications onto the database.  
Collaborators: Notification, Registration

### ImageRepository
**Responsibilities:** Handle image-related queries (create, read, update, and delete) for moderation purposes.  
**Collaborators:** ImageAsset

### LotteryEngine / CapacityPolicy / WaitingList
**Responsibilities:** Handle drawing winners at random, manage entrant status & capacity checks.  
**Collaborators:** Event, Registration

# User Interface Mockups and Storyboard Sequences
## Storyboard Screen Descriptions

<img width="fit" height="fit" alt="PP3_v1_hotpot1_storyboard_mockups_admin_screens" src="https://github.com/user-attachments/assets/82e5d9a6-dbca-4a89-aa3c-cbcf1a14441b" />    

**Entrant Screens**  
<img width="fit" height="fit" alt="PP3_v1_hotpot1_storyboard_mockups_entrant_screens" src="https://github.com/user-attachments/assets/d323eec6-a040-4b2d-a2d8-0d9fc93a9d0c" />    

**Organizer Screens**  
<img width="fit" height="fit" alt="PP3_v1_hotpot1_storyboard_mockups_organizer_screens" src="https://github.com/user-attachments/assets/a272486d-a478-4959-8ed8-f367d4e83b72" />        

<img width="fit" height="fit" alt="PP3_v1_hotpot1_storyboard_mockups_organizer_functions" src="https://github.com/user-attachments/assets/7cb24149-fe85-4562-92e4-e0e58d4e7c0b" />    

<img width="fit" height="fit" alt="PP3_v1_hotpot1_storyboard_mockups_alerts" src="https://github.com/user-attachments/assets/93677307-8aab-49b5-80ce-0541d31b298d" />    

<img width="fit" height="fit" alt="PP3_v1_hotpot1_storyboard_mockups_pop_ups" src="https://github.com/user-attachments/assets/3276191f-58af-4e50-8f7b-26a9c780ce83" />    


## Storyboard Use Case Flows
<img width="fit" height="fit" alt="PP3_v1_hotpot1_storyboard_userflow" src="https://github.com/user-attachments/assets/fc574f3e-66da-408e-9f7c-d76c2dd8d809" />