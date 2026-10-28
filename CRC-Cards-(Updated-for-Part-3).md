### **Entrant**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Browse campsites (scanning QR codes, direct searches or filtering) | App            |
| Enter/leave waiting lists                             | Campsite       |
| Accept/reject a campsite if they’ve won a lottery     | WaitingList    |
| View notifications regarding lottery win/lose status and messages from owners | Campsite Owner |
| View reservations (past, active and upcoming)         | Lottery        |
| Update name, email, phone number, opt-in for notifications | Reservation    |
| Delete profile                                        | Bookings       |
| View app policy & guidelines                          | Message        |
| Rate campsites                                        | Notification   |
|                                                       | Photo          |


### **Campsite Owner**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Add/Delete/Update/View their campsites (name, location, description, occupancy, location, images, tags)| App            |
| Set lottery winner limits, lottery timelines, waiting list capacities | Campsite       |
| Set booking/reservation timelines                     | WaitingList    |
| Reject reservations                                   | Entrant        |
| View reservations (past, active, upcoming, cancelled) | Lottery        |
| Message entrants in their campsite waiting list / reserved campsite | Reservation    |
| View all notifications sent                           | Bookings       |
| Generate promotional QR codes                         | Message        |
|                                                       | Notification   |
|                                                       | Photo          |


### **Admin**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| View all message & notification logs                  | App            |
| Browse & delete profiles (entrants and owners), images, campsites | Entrant        |
| Act as a campsite owner and entrant                   | Campsite Owner |
|                                                       | Campsite       |
|                                                       | Photo          |
|                                                       | Message        |


### **Reservation**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Record entrant                                        | App            |
| Record campsite & owner                               | Lottery        |
| Record start & end dates                              | Notification   |
| Viewed/managed by entrants & campsite owners          | Campsite       |
| Prompt confirmation notifications                     | Campsite Owner |
|                                                       | Entrant        |
|                                                       | Bookings       |


### **Campsite**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Information to entrant (name, location, occupancy, price, rating, promotional images, rules, availability, owner) | App            |
| Able to be booked by lottery-winning entrants            | Lottery        |
| Have waiting lists that can be joined/left by entrants and adjusted by campsite owners | Reservation   |                      
|                                                       | WaitingList    |
|                                                       | Lottery        |
|                                                       | Entrant           |
|                                                       | Campsite Owner |
| | Bookings|
| | Photo|


### **Photo**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Promote campsites                                     | App            |
| Part of a entrant's/campsite owner's profile               | Campsite       |
|                                                       | Campsite Owner |
|                                                       | Entrant        |
|                                                       | Admin          |

### **Lottery**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Know its applicable campsite                          | WaitingList    |
| Know the registration and booking periods             | Campsite       |
| Know how many winners to pick                         | Campsite Owner |
| Draw winners when registration closes                 | Entrant        |
| Notify winners and losers                             | Reservation    |
| Allow winning entrants to make a reservation          | Notification   |
|                                                       | App            |


### **WaitingList**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Know which entrants joined for a campsite lottery     | Entrant        |
| Allow campsite owners to notify entrants enrolled in a waiting list | Campsite |
| Add and remove entrants                                  | Campsite Owner |
| Enforce an optional capacity limit                    | Lottery        |
| Hand enrolled entrants to the lottery for the draw            | App            |
| Connected to FireBase for database functionality      | Notification   |
|                                                       | Message        |


### **Bookings**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Hold the list of reservations for entrants and campsite owners | Reservation |
| Split them into active, past and cancelled            | Campsite       |
| Give the booked dates and free dates for a campsite   | Entrant        |
| Connected to FireBase for database functionality      | Campsite Owner |
|                                                       | App            |


### **App**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Identify user by device ID on launch                  | Entrant          |
| Show the right tabs for the role (entrant, owner, admin) | Campsite Owner |
| Let an admin access entrant and campsite owner functionality        | Admin          |
| Show the policy and guidelines                        | Campsite       |
| Manage app flow (acts as a main class/function) + contains the implementation of all other classes + functionality | Lottery |
|                                                       | Reservation    |
|                                                       | Notification   |
|                                                       | Bookings       |
|                                                       | WaitingList    |
|                                                       | Message        |


### **Notification**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Know its sender, receiver, text and time (summarize message info) | Entrant |
| Convey its purpose: won, lost, confirmed, cancelled, owner announcement, etc | Campsite Owner |
| Skip entrants who opted out of notifications             | Lottery        |
| Stay on record for the admin log                      | Reservation    |
|                                                       | WaitingList    |
|                                                       | Message        |
|                                                       | App            |


### **Message**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Know its sender, receiver, reservation, text and time | Entrant |
| Stay on record for the admin log                      | Campsite Owner |
| Prompt a notification if entrant opted in for notifications | Notification |
|                                                       | Reservation    |
|                                                       | Admin          |
|                                                       | App            |


### **MessageDB**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Store all messages | Message |
| Connected to FireBase | App |


### **UserDB**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Store all user (entrant, owner, admin) data | Entrant |
| Connected to FireBase | Campsite Owner |
| | Admin |
| | App |


### **CampsiteDB**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Store all campsite data (the fields mentioned in the User CRC Card) | Campsite |
| Connected to FireBase | App |

