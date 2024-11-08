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


