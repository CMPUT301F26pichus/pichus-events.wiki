### **Entrant**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Browse campsites                                      | App            |
| Enter/leave waiting lists                             | Campsite       |
| Accept/reject a campsite if they’ve won a lottery     | WaitingList    |
| View notifications                                    | Campsite Owner |
| View reservations                                     | Lottery        |
| Manage profile                                        | Reservation    |
|                                                       | Bookings       |
|                                                       | Message        |
|                                                       | Notification   |
|                                                       | Photo          |


### **Campsite Owner**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Add/Delete/Update their campsites                     | App            |
| Set lottery winner limits                             | Campsite       |
| Set booking/reservation timelines                     | WaitingList    |
| Reject reservations                                   | Entrant        |
| View reservations                                     | Lottery        |
| Message entrants                                      | Reservation    |
| View notifications                                    | Bookings       |
| Manage profile                                        | Message        |
|                                                       | Notification   |
|                                                       | Photo          |


### **Admin**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| View message logs                                     | App            |
| Browse + delete profiles                              | Entrant        |
| Act as a campsite owner and entrant                   | Campsite Owner |
| Browse + remove campsites                             | Campsite       |
|                                                       | Photo          |
|                                                       | Message        |


### **Reservation**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Record entrant                                        | App            |
| Record campsite + owner                               | Lottery        |
| Record start + end dates                              | Notification   |
| Viewed/managed by entrants + campsite owners          | Campsite       |
| Prompt confirmation notifications                     | Campsite Owner |
|                                                       | Entrant        |
|                                                       | Bookings       |


### **Campsite**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Information to entrant                                   | App            |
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
|                                                       | Notification   |
|                                                       | Message        |


### **Bookings**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Hold the list of reservations for entrants and campsite owners | Reservation |
| Split them into active, past and cancelled            | Campsite       |
| Give the booked dates and free dates for a campsite   | Entrant        |
|                                                       | Campsite Owner |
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








