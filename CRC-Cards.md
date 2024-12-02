### ProfileAdapter

|Responsibilities|Collaborators|
|------------|------|
|Display profiles in a list|Profile, BrowseProfileAdmin|
|Handle profile selection for further actions|Profile, BrowseProfileAdmin|


### Profile

|Responsibilities|Collaborators|
|------------|------|
|Manage profile information (name, profile image)|ProfileAdapter, RemoveProfileFragment|


### RemoveProfileFragment

|Responsibilities|Collaborators|
|------------|------|
|Confirm profile removal|Profile, RemoveProfileDialogListener|


### BrowseProfileAdmin

|Responsibilities|Collaborators|
|------------|------|
|Display profile list and manage admin actions|ProfileAdapter, Profile, FirebaseFirestore|



### FirebaseFirestore

|Responsibilities|Collaborators|
|------------|------|
|Store and retrieve profile data|Profile, BrowseProfileAdmin, ImageAdapter|

### EventArrayAdapter

|Responsibilities|Collaborators|
|------------|------|
|Display events in a list|Event, EventActivity|
|Handle event selection for details|Event, EventActivity|

### EventActivity

|Responsibilities|Collaborators|
|------------|------|
|Display and manage event information|EventArrayAdapter, FirebaseFirestore, Event|

### Event

|Responsibilities|Collaborators|
|------------|------|
|Store event details (name, time, image)|EventArrayAdapter, DeleteEventFragment|


### DeleteEventFragment

|Responsibilities|Collaborators|
|------------|------|
|Confirm event deletion|DeleteEventDialogListener, Event|


### FacilityArrayAdapter

|Responsibilities|Collaborators|
|------------|------|
|Display facilities in a list |Facility, FacilityActivity|


### FacilityActivity

|Responsibilities|Collaborators|
|------------|------|
|Display and manage facility information |FacilityArrayAdapter, FirebaseFirestore|


### Facility

|Responsibilities|Collaborators|
|------------|------|
|Manage facility information (name, address) |FacilityArrayAdapter, DeleteFacilityFragment|


### DeleteFacilityFragment

|Responsibilities|Collaborators|
|------------|------|
|Confirm facility deletion|Facility, DeleteFacilityDialogListener|


### OrganizerPageActivity

|Responsibilities|Collaborators|
|------------|------|
|Display organizer page and manage actions|FirebaseFirestore, EditFacilityFragment|
|Fetch and display organizer's events|FirebaseFirestore, Event|



### EditFacilityFragment

|Responsibilities|Collaborators|
|------------|------|
|Update facility name|OrganizerPageActivity, OnFacilityNameUpdatedListener|



### Organizer

|Responsibilities|Collaborators|
|------------|------|
|Store organizer information (facility name, events)|OrganizerPageActivity, FirebaseFirestore|



### OrganizerSignUpActivity

|Responsibilities|Collaborators|
|------------|------|
|Sign up and create organizer profile|FirebaseFirestore, Organizer|
|Save organizer information to Firestore|FirebaseFirestore, Organizer|



### EventDetailActivity

|Responsibilities|Collaborators|
|------------|------|
|Display event details, including QR code|Event, FirebaseFirestore|


### EventListActivity

|Responsibilities|Collaborators|
|------------|------|
|Display a list of available events|Event, FirebaseFirestore|



### HandleEXIF

|Responsibilities|Collaborators|
|------------|------|
|Manage EXIF data and handle image rotation||



### ImageGenerator

|Responsibilities|Collaborators|
|------------|------|
|Generate user-specific images (e.g., avatars)||


### JoinWaitlist

|Responsibilities|Collaborators|
|------------|------|
|Display event details and handle waitlist joining|Event, JoinWaitlistFragment, FirebaseFirestore|


### JoinWaitlistFragment

|Responsibilities|Collaborators|
|------------|------|
|Allow user to confirm waitlist joining|Profile, JoinWaitlist|



### StatusFragment

|Responsibilities|Collaborators|
|------------|------|
|Show and manage event invitation status|Event, JoinWaitlist, FirebaseFirestore|



### UserSignUpActivity

|Responsibilities|Collaborators|
|------------|------|
|Register new user, save user profile|FirebaseFirestore, Profile|



### ViewEvents

|Responsibilities|Collaborators|
|------------|------|
|Display and manage user-specific events|EventAdapter, StatusFragment, FirebaseFirestore|



### ViewProfile

|Responsibilities|Collaborators|
|------------|------|
|Display user profile and allow profile updates|FirebaseFirestore, Profile|



### WaitlistAdapter

|Responsibilities|Collaborators|
|------------|------|
|Display users on the waitlist|Profile, JoinWaitlist|


### Notification

|Responsibilities|Collaborators|
|------------|------|
|Add notifications to a device's notification queue|Firebase Firestore|
|Fetch and display notifications for a user.|Firebase Firestore, EventDetailsActivity|


### EventDetailsActivity

|Responsibilities|Collaborators|
|------------|------|
|Display detailed information about an event.|Firebase Firestore, Glide (image loader)|
|Handle user sign-up for events.|FusedLocationProviderClient, Firebase Firestore|


### EntrantMain

|Responsibilities|Collaborators|
|------------|------|
|Display the main screen for entrants.|Firebase Firestore|
|Fetch and display user notifications.|Firebase Firestore, Notification|
|Navigate to profile, QR scanner, and event viewing pages.|QrScannerActivity, ViewEvents|


### QrScannerActivity

|Responsibilities|Collaborators|
|------------|------|
|Scan QR codes and retrieve event information.|Firebase Firestore, Barcode Scanner|
|Navigate users to event details.|EventDetailsActivity|


### MainActivity

|Responsibilities|Collaborators|
|------------|------|
|Determine user role based on device ID.|Firebase Firestore, Device Settings |
|Navigate users to the appropriate screen.|EntrantMain, OrganizerPageActivity, AdminMain | 


### EventDetailsActivityOrganizer

|Responsibilities|Collaborators|
|------------|------|
|Display event details for organizers.|Firebase Firestore, Glide (image loader)|
|Allow organizers to update the event poster|Firebase Storage, Notification|
|Notify users of changes to the event poster.|Firebase Firestore, Notification|


### ViewFinalEntrantsEventActivity

|Responsibilities|Collaborators|
|------------|------|
|Display a list of final entrants for an event.|EntrantsAdapter, Firebase Firestore|
|Allow organizers to cancel entrants.|Firebase Firestore, WriteBatch|
|Allow organizers to sample entrants from the waitlist.|SamplerImplementation, Firebase Firestore|


### CancelEntrant

|Responsibilities|Collaborators|
|------------|------|
|Automatically cancel entrants who missed the signup deadline.|Firebase Firestore, AlertDialog|


### EntrantInvited

|Responsibilities|Collaborators|
|------------|------|
|Display a list of invited entrants.|Firebase Firestore, Profile|


### ListEvents

|Responsibilities|Collaborators|
|------------|------|
|Display a list of events for an organizer.|Firebase Firestore, EventAdapter|


### MapEntrants

|Responsibilities|Collaborators|
|------------|------|
|Display the geolocations of entrants on a map.|Google Maps SDK, Firebase Firestore|


### SystemSample

|Responsibilities|Collaborators|
|------------|------|
|Sample attendees from the waitlist.|Firebase Firestore, Profile|


### SamplerImplementation

|Responsibilities|Collaborators|
|------------|------|
|Handle the logic for sampling attendees from the waitlist.|Firebase Firestore, WriteBatch|


### DeadlineFragment

|Responsibilities|Collaborators|
|------------|------|
|Display a date picker dialog for setting an event deadline.|EventDetailsActivityOrganizer|


### EventsAdapter

|Responsibilities|Collaborators|
|------------|------|
|Display a list of events in a RecyclerView.|RecyclerView, ViewHolder|


### EventListActivity

|Responsibilities|Collaborators|
|------------|------|
|Display a message indicating no events exist.|None|


### AdminMain

|Responsibilities|Collaborators|
|------------|------|
|Display the main screen for admins.|Firebase Firestore, MainActivity|


### RemoveImageFragment

|Responsibilities|Collaborators|
|------------|------|
|Allow admins to remove images|Firebase Storage, Firebase Firestore|


### EntrantsAdapter

|Responsibilities|Collaborators|
|------------|------|
|Display a list of entrants in a RecyclerView.|RecyclerView, ViewFinalEntrantsEventActivity|





