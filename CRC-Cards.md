### **User**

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
| Reject reservations                                   | User           |
| View reservations                                     | Lottery        |
| Message users                                         | Reservation    |
| View notifications                                    | Bookings       |
| Manage profile                                        | Message        |
|                                                       | Notification   |
|                                                       | Photo          |


### **Admin**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| View message logs                                     | App            |
| Browse + delete profiles                              | User           |
| Act as a campsite owner and user                      | Campsite Owner |
| Browse + remove campsites                             | Campsite       |
|                                                       | Photo          |
|                                                       | Message        |


### **Reservation**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Record user                                           | App            |
| Record campsite + owner                               | Lottery        |
| Record start + end dates                              | Notification   |
| Viewed/managed by users + campsite owners             | Campsite       |
| Prompt confirmation notifications                     | Campsite Owner |
|                                                       | User           |
|                                                       | Bookings       |


### **Campsite**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Information to user                                   | App            |
| Able to be booked by lottery-winning users            | Lottery        |
| Have waiting lists that can be joined/left by users and adjusted by campsite owners | Reservation   |                      
|                                                       | WaitingList    |
|                                                       | Lottery        |
|                                                       | User           |
|                                                       | Campsite Owner |
| | Bookings|
| | Photo|


### **Photo**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Promote campsites                                     | App            |
| Part of a user/campsite owner's profile               | Campsite       |
|                                                       | Campsite Owner |
|                                                       | User           |
|                                                       | Admin          |

### **Lottery**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Know its applicable campsite or campsites             | WaitingList    |
| Know the registration and booking periods             | Campsite       |
| Know how many winners to pick                         | Campsite Owner |
| Draw winners when registration closes                 | User           |
| Notify winners and losers                             | Reservation    |
| Allow winners to make a reservation                   | Notification   |
|                                                       | App            |


### **WaitingList**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Know which users joined for a campsite                | User           |
| Allow campsite owners to notify users enrolled in a waiting list | Campsite |
| Add and remove users                                  | Campsite Owner |
| Enforce an optional capacity limit                    | Lottery        |
| Hand its users to the lottery for the draw            | App            |
|                                                       | Notification   |
|                                                       | Message        |


### **Bookings**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Hold the list of reservations for users and campsite owners | Reservation |
| Split them into active, past and cancelled            | Campsite       |
| Give the booked dates and free dates for a campsite   | User           |
|                                                       | Campsite Owner |
|                                                       | App            |


### **App**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Find the user by device ID on launch                  | User           |
| Show the right tabs for the role (user, owner, admin) | Campsite Owner |
| Let an admin act as a user and campsite owner         | Admin          |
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
| Know its sender, receiver, text and time (summarize message info) | User |
| Convey its purpose: won, lost, confirmed, cancelled, owner announcement | Campsite Owner |
| Skip users who opted out of notifications             | Lottery        |
| Stay on record for the admin log                      | Reservation    |
|                                                       | WaitingList    |
|                                                       | Message        |
|                                                       | App            |


### **Message**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Know its sender (owner), receiver (user), reservation, text and time | User |
| Stay on record for the admin log                      | Campsite Owner |
| Prompt a notification if user opted in for notifications | Notification |
|                                                       | Reservation    |
|                                                       | Admin          |
|                                                       | App            |








