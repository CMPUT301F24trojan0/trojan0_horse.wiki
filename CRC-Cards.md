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