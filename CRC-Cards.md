### Profile

|Responsibilities|Collaborators|
|------------|------|
|stores basic entrant details like name, email, phone and profile picture||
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