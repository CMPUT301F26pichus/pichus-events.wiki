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
| Know its campsite or campsites                        | WaitingList    |
| Know the registration and booking periods             | Campsite       |
| Know how many winners to pick                         | Campsite Owner |
| Draw winners when registration closes                 | User           |
| Tell winners and losers                               | Reservation    |
| Create a reservation for each winner who accepts      | Notification   |


### **WaitingList**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Know which users joined for a campsite                | User           |
| Add and remove users                                  | Campsite       |
| Enforce an optional capacity limit                    | Campsite Owner |
| Hand its users to the lottery for the draw            | Lottery        |


### **Bookings**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Hold the list of reservations for one user or one campsite | Reservation |
| Split them into active, past and cancelled            | Campsite       |
| Give the booked dates and free dates for a campsite   | User           |
| Give the reservations shown in the Reservations tab   | Campsite Owner |


### **App**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Find the user by device ID on launch                  | User           |
| Show the right tabs for the role (user, owner, admin) | Campsite Owner |
| Let an admin switch views                             | Admin          |
| Show the policy and guidelines                        |                |


### **Notification**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Know who it is sent to                                | User           |
| Carry the text: lottery win, lottery loss, or an owner update | Campsite Owner |
| Go to a whole waiting list or to chosen users         | Lottery        |
| Not be sent to a user who turned notifications off    | WaitingList    |
| Show in the user's Notifications tab                  | Reservation    |


### **Message**

| Responsibilities                                      | Collaborators  |
|-------------------------------------------------------|----------------|
| Know its sender, recipient and time sent              | Campsite Owner |
| Hold the message text                                 | User           |
| Be kept in a log an admin can review                  | Admin          |







