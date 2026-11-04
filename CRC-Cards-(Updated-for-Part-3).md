### **Entrant**

| Responsibilities                                                                                      | Collaborators  |
|-------------------------------------------------------------------------------------------------------|----------------|
| Browse campsites (scanning QR codes, direct searches or filtering)                                    | App            |
| Join or leave a campsite's waiting list from Campsite Info                                            | Campsite       |
| If won: pick dates in the booking period, confirm or decline. If won several, pick one campsite first | WaitingList    |
| View notifications regarding lottery win/lose status and messages from owners                         | Campsite Owner |
| View active, past and cancelled reservations, cancel an active one, download one as CSV               | Lottery        |
| Update name, email, phone number, opt-in for notifications                                            | Reservation    |
| Delete profile                                                                                        | Bookings       |
| View app policy & guidelines                                                                          | Message        |
| Message campsite owners                                                                               | Notification   |
| Rate campsites 1 to 5 stars from a past reservation                                                   | Photo          |


### **Campsite Owner**

| Responsibilities                                                                                                      | Collaborators  |
|-----------------------------------------------------------------------------------------------------------------------|----------------|
| Add/Delete/Update/View their campsites (name, description, location on a map, max occupancy, amenities, tags, images) | App            |
| Create or edit a lottery for one or many campsites: registration period, booking period, number of winners, optional waitlist capacity                                       | WaitingList |
| View a lottery's waiting list, and its winners once complete                                                          | Campsite       |
| Reject a reservation, see whether the camper accepted the rules and policies                                          | Entrant        |
| View reservations (past, active, upcoming, cancelled)                                                                 | Lottery        |
| Message entrants in their campsite waiting list / reserved campsite                                                   | Reservation    |
| View notifications they sent to entrants (sent tab)                                                                   | Bookings       |
| Generate promotional QR codes                                                                                         | Message        |
|                                                                                                                       | Notification   |
|                                                                                                                       | Photo          |
           

### **Admin**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| View all message & notification logs                  | App            |
| Browse profiles by username and images by photo ID, remove either. Remove a campsite from its info page | Entrant |
| Act as a campsite owner and entrant                   | Campsite Owner |
|                                                       | Campsite       |
|                                                       | Photo          |
|                                                       | Message        |
|                                                       | Notification   |


### **Reservation**

| Responsibilities                                                         | Collaborators       |
|--------------------------------------------------------------------------|---------------------|
| Know its entrant, owner, campsite, start and end dates, number of guests | Entrant             |
| Know its status: active, past, cancelled, rejected                       | Campsite Owner      |
| Know whether the camper accepted the campsite's rules and policies       | Campsite            |
| Be cancelled by the entrant or rejected by the owner                     | Lottery             |
| Export its details as a CSV                                              | LotteryService      |
| Hold the entrant's star rating after the stay                            | NotificationService |
|                                                                          | Bookings            |
|                                                                          | ReservationDB       |


### **Campsite**

| Responsibilities                                                                                                           | Collaborators  |
|----------------------------------------------------------------------------------------------------------------------------|----------------|
| Know its name, description, location (map pin), max occupancy, price per night, amenities, tags, rules and policies, owner | Campsite Owner |
| Know its photos and its average star rating                                                                                | Photo          |
| Know its booked dates                                                                                                      | Bookings       |
| Have a QR code that opens its listing                                                                                      | Entrant        |
| Be listed in a lottery by its owner                                                                                        | Lottery        |
| Be removed by its owner or an admin                                                                                        | Admin          |
|                                                                                                                            | CampsiteDB     |


### **Photo**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Know its photo ID, image file and uploader            | App            |
| Belong to a campsite listing or a user profile        | Campsite       |
| Be found by photo ID and removed by an admin          | Campsite Owner |
|                                                       | Entrant        |
|                                                       | Admin          |


### **Lottery**

| Responsibilities                                             | Collaborators  |
|--------------------------------------------------------------|----------------|
| Know its campsites (one or many)                              | WaitingList    |
| Know the registration and booking periods                    | Campsite       |
| Know how many winners to pick                                | Campsite Owner |
| Know its status: open or complete, and its winners once drawn | Entrant        |
|                                                              | LotteryService |
|                                                              | LotteryDB      |
|                                                              | App            |


### **LotteryService**

| Responsibilities                                                                                 | Collaborators       |
|--------------------------------------------------------------------------------------------------|---------------------| 
| When registration closes, draw random winners from the waiting list, up to the number of winners | Lottery             |
| Mark the lottery complete                                                                        | WaitingList         |
| Open a pending reservation for each winner                                                       | Reservation         |
| Ask NotificationService to tell winners and losers                                               | NotificationService |


### **WaitingList**

| Responsibilities                                                    | Collaborators  |
|---------------------------------------------------------------------|----------------|
| Know which entrants joined for a campsite lottery                   | Entrant        |
| Let the owner see who joined                                        | Campsite       |
| Add and remove entrants                                             | Campsite Owner |
| Enforce an optional capacity limit                                  | Lottery        |
| Hand enrolled entrants to the lottery for the draw                  | LotteryService |
|                                                                     | LotteryDB      |
|                                                                     | App            |


### **Bookings**

| Responsibilities                                               | Collaborators  |
|----------------------------------------------------------------|----------------|
| Hold the list of reservations for entrants and campsite owners | Reservation    |
| Split them into active, past and cancelled                     | Campsite       |
| Give the booked dates and free dates for a campsite            | Entrant        |
|                                                                | ReservationDB  |
|                                                                | App            |


### **App**

| Responsibilities                                                                                                   | Collaborators  |
|--------------------------------------------------------------------------------------------------------------------|----------------|
| Identify user by device ID on launch                                                                               | Entrant        |
| Show the right tabs for the role (entrant, owner, admin)                                                           | Campsite Owner |
| Let an admin access entrant and campsite owner functionality                                                       | Admin          |
| Show the policy and guidelines                                                                                     | UserDB         |
| Start the app and send the user to the right first screen                                                          |                |


### **Notification**

| Responsibilities                                                                                                                | Collaborators       |
|---------------------------------------------------------------------------------------------------------------------------------|---------------------|
| Know its sender, receiver, text and time                                                                                        | Entrant             |
| Know its type: lottery won, lottery lost, joined waiting list, reservation confirmed, reservation cancelled, owner announcement | Campsite Owner      |
|                                                                                                                                 | NotificationService |


### **NotificationService**

| Responsibilities                                                | Collaborators  |
|-----------------------------------------------------------------|----------------|
| Send a notification to one user or a list of users              | Notification   | 
| Skip users who opted out                                        | Entrant        |
| Save every sent notification for the admin log                  | NotificationDB |
| Called by lottery draws, reservation changes and owner messages | LotteryService |
|                                                                 | Reservation    |
|                                                                 | Message        |


### **Message**

| Responsibilities                                      | Collaborators       |
|-------------------------------------------------------|---------------------|
| Know its sender, receiver, reservation, text and time | Entrant             |
| Stay on record for the admin log                      | Campsite Owner      |
| Hand new messages to NotificationService              | NotificationService |
|                                                       | Reservation         |
|                                                       | Admin               |
|                                                       | App                 |


### **MessageDB**

| Responsibilities       | Collaborators  |
|------------------------|----------------|
| Store all messages     | Message        |
| Connected to FireBase  | App            |
 

### **UserDB**

| Responsibilities                            | Collaborators  |
|---------------------------------------------|----------------|
| Store all user (entrant, owner, admin) data | Entrant        |
| Connected to FireBase                       | Campsite Owner |
|                                             | Admin          |
|                                             | App            |


### **CampsiteDB**

| Responsibilities                                                        | Collaborators |
|-------------------------------------------------------------------------|---------------|
| Store all campsite data (the fields mentioned in the Campsite CRC Card) | Campsite      |
| Connected to FireBase                                                   | App           |


### **ReservationDB**

| Responsibilities       | Collaborators |
|------------------------|---------------|
| Store all reservations | Reservation   |
| Connected to FireBase  | Bookings      |
|                        | App           |  


### **LotteryDB**

| Responsibilities                            | Collaborators |
|---------------------------------------------|---------------|
| Store all lotteries and their waiting lists | Lottery       |
| Connected to FireBase                       | WaitingList   |
|                                             | App           |


### **NotificationDB**

| Responsibilities                          | Collaborators       |
|-------------------------------------------|---------------------|
| Store every sent notification (admin log) | Notification        |
| Connected to FireBase                     | NotificationService |
|                                           | App                 |