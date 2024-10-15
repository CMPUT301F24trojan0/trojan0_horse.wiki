### MainActivity

|Responsibilities|Collaborators|
|------------|------|
|initial sign up of entrants and organisers|Profile, FacilityProfile|
|allows entrants to sign up for events|Profile, Event, QR|
|allows facilities to create events|Event, FacilityEventsAdapter, WaitlistAdapter, QR|
|does random sampling for waitlisted people|Event, WaitlistAdapter|

### Profile

|Responsibilities|Collaborators|
|------------|------|
|stores basic entrant details||
|connect profile to respective image, allows for edits|Image|
|collects events signed up for|Event, SignedUpEventsAdapter|
|enable/disable notifications|Notifications|

### ProfileAdapter

|Responsibilities|Collaborators|
|------------|------|
|stores a dynamic list of all profiles|Profile, Image|

### Image

|Responsibilities|Collaborators|
|------------|------|
|accepts profile picture and poster from gallery|Profile|
|connects it to entrant/event and allows for edits|Profile, Event|

### ImageAdapter

|Responsibilities|Collaborators|
|------------|------|
|stores a dynamic list of all images/ photos for admin|Image|

### Event

|Responsibilities|Collaborators|
|------------|------|
|stores organizers facility profile, geolocation and event description|FacilityProfile|
|stores organizers event poster|Image|
|stores names of user in waitlist for each event|WaitlistAdapter|
|calls QR class for generation and association|QR|

### EventAdapter

|Responsibilities|Collaborators|
|------------|------|
|contain a dynamic list of all events ever published in the app|Event|

### FacilityProfile

|Responsibilities|Collaborators|
|------------|------|
|name and managing events|Event|
|collects events organizer has put up|EventAdapter|
|can see all the entrants signed up for their events|FacilityEventsAdapter|
|Can display all the event posters|Image|

### FacilityEventsAdapter

|Responsibilities|Collaborators|
|------------|------|
|contains a dynamic list of all the events organized by a facility|EventAdapter|
|takes in FacilityProfile as an argument and returns all the events they've organized|FacilityProfile|

### SignedUpEventsAdapter

|Responsibilities|Collaborators|
|------------|------|
|contains a dynamic list of all the events an entrant signed up for |EventAdapter|
|takes in Profile as an argument and returns all the events they've signed |Profile|

### WaitlistAdapter

|Responsibilities|Collaborators|
|------------|------|
|The objects the Waitlist consists of is a Profile |Profile|
|A dynamic list of profiles, is the parent class in the inheritance relationship| ProfileAdapter|
|Stores profile picture| Image|

### QR

|Responsibilities|Collaborators|
|------------|------|
|Each Event as an associated QR code stored with it |Event|


### Notifications

|Responsibilities|Collaborators|
|------------|------|
|Organizers can choose to get or halt notifications for the event|FacilityProfile|
|Entrant gets to enable or disable pop-up fragments |Profile|


